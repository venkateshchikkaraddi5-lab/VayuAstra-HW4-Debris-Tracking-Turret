# VayuAstra: Predictive AI Debris-Tracking Pan-Tilt Turret

**STAR FORGE Hackathon | Hardware Track | Problem Statement HW-4 (Debris Tracking Pan-Tilt)**
**Team:** VayuAstra | **Team Leader:** Venkatesh Rajashekhar Chikkaraddi

A low-cost turret (Raspberry Pi 4 + Pi Camera Module 3 + two servos) that **finds a target, locks on, predicts where it is moving and follows it smoothly**. A tennis ball stands in for a piece of space debris. At the same time it **detects people** and raises an alert, but **never follows them**. A live web dashboard shows everything on any phone or laptop.

![Live dashboard](dashboard.png)

## Demo and presentation

- Demo video: [VayuAstra_demo.mp4](VayuAstra_demo.mp4)
- Presentation: [VayuAstra_HW4_STARFORGE.pptx](VayuAstra_HW4_STARFORGE.pptx)
- Short overview deck: [VayuAstra_Project_Overview.pptx](VayuAstra_Project_Overview.pptx)

---

## Why

Space-debris trackers must follow objects and predict where they will be. A tracker that steers to the *last seen* position always lags, and camera + servo delay makes it overshoot and zigzag. VayuAstra estimates **angle and angular rate** with a Kalman filter, matches every camera frame to the turret angle at the moment it was taken, and aims ahead.

## Features

- **Precise target lock:** HSV colour band + shape tests (solidity, roundness); locks only after 3 consistent frames; ignores look-alikes (stars, posters, wires, skin)
- **Kalman filter in turret angles:** position + angular rate, predicts 0.3 s ahead
- **Delay compensation:** camera time-stamp + servo model history removes the zigzag
- **Smooth control:** aims 0.22 s ahead, speed-limited to 60 deg/s, 0.6 deg dead-band
- **Search and re-acquire:** sweeps when the target is lost, re-locks automatically
- **Lock integrity check:** drops a lock that no longer looks like the target (within 1.5 s)
- **Human detection (flag only):** YOLOv4-tiny (COCO) + Haar face detectors; red box, alert, snapshot
- **Auto-calibration:** camera measures servo directions and degrees-per-pixel (phase correlation)
- **Distance and speed:** from the known 6.7 cm target size
- **HUD + live web dashboard:** status, distance, speed, lock %, radar, FPS / distance graphs

## Hardware

| Part | Role |
|---|---|
| Raspberry Pi 4 (64-bit Raspberry Pi OS) | vision, AI, control |
| Raspberry Pi Camera Module 3 (IMX708) | camera on the turret |
| PCA9685 16-channel PWM driver (I2C) | steady servo pulses |
| MG996R servo, channel 0 | pan (left-right) |
| MG90S servo, channel 1 | tilt (up-down) |
| 5 V SMPS (separate supply) | servo power |

### Wiring

| PCA9685 | Raspberry Pi |
|---|---|
| VCC | pin 1 (3.3 V) |
| SDA | pin 3 (GPIO2) |
| SCL | pin 5 (GPIO3) |
| GND | pin 9 (GND) |
| V+ / GND green terminal | 5 V SMPS (never the Pi's 5 V) |

Power on: Pi first, then SMPS. Power off: SMPS first, then Pi.

## Software setup (on the Pi)

```bash
sudo apt update
sudo apt install -y python3-opencv python3-picamera2 python3-smbus i2c-tools opencv-data
sudo raspi-config nonint do_i2c 0
echo "dtparam=i2c_arm_baudrate=10000" | sudo tee -a /boot/firmware/config.txt
sudo reboot
```

Download the YOLOv4-tiny model (about 23 MB):

```bash
mkdir -p ~/models && cd ~/models
wget -O yolov4-tiny.cfg https://raw.githubusercontent.com/AlexeyAB/darknet/master/cfg/yolov4-tiny.cfg
wget -O yolov4-tiny.weights https://github.com/AlexeyAB/darknet/releases/download/darknet_yolo_v4_pre/yolov4-tiny.weights
```

Copy the files from `src/` into your home folder (`~`).

## Run

```bash
python3 ~/calib_dirs.py      # once: measures servo directions + degrees per pixel
python3 ~/vayu_v5.py         # main program
```

Dashboard: open `http://vayuastra.local:8080` (or `http://<Pi IP>:8080`) on a device on the same Wi-Fi.

### Keys (click the video window first)

| Key | Action |
|---|---|
| click on target | add a colour sample (do 5-6 in different light) |
| `x` | clear colour samples |
| `d` | distance calibration (target exactly 1.0 m away) |
| `a` | search on / off |
| `h` | hold at home / resume tracking |
| `m` | show colour mask |
| `s` | servos on / off (emergency stop) |
| `q` | quit (turret returns home) |

## How it works

```
Camera (time-stamped frame)
  -> Colour + shape detection -> 3-frame confirmation -> LOCK
  -> Pixel to angle (calibrated deg/pixel, turret angle at capture time)
  -> Kalman filter [az, el, rate_az, rate_el]
  -> Aim 0.22 s ahead -> smooth, speed-limited command -> PCA9685 -> servos
Parallel thread: YOLOv4-tiny + Haar faces -> people boxed and reported, never tracked
```

## Results (measured on our turret)

| Metric | Result |
|---|---|
| Continuous lock | 45.4 s, target seen in 100% of frames |
| Lost to re-locked | about 2 s |
| Distance at a measured 1.0 m | 0.97-1.04 m |
| Frame rate (full loop) | 14-22 FPS; target detection < 1 ms |
| False locks on faces / stars after fixes | none in our tests |

Simulation (0.09 s camera delay, slow servo): delay compensation cut direction reversals on a still target from 15 to 0 and overshoot from 9.4 deg to 0.7 deg.

## Repository layout

```
src/        vayu_v5.py (main), vayu_hud.py, vayu_web.py, vayu_web.html, calib_dirs.py, vayu_v4.py (backup)
README.md   this file
*.pptx      presentations
*.mp4       demo video
```

## Team VayuAstra

Team Leader: Venkatesh Rajashekhar Chikkaraddi

## References

Kalman (1960); Welch and Bishop, TR 95-041; Bochkovskiy et al., YOLOv4 (2020); Lin et al., COCO (2014); Viola and Jones (2001); Kuglin and Hines, phase correlation (1975); OpenCV; NXP PCA9685 datasheet; ESA Space Debris Office statistics.

## License

MIT
