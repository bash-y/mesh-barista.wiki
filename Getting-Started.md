# Getting Started

## Build

1. Arduino IDE with the ESP32 board package. Libraries: ArduinoJson; Adafruit SSD1306 and Adafruit GFX
   for Nodes 2 and 3.
2. Open each `nodeN_*/nodeN_*.ino` and set `MESH_SSID` and `MESH_PASSWORD` (8+ characters), the same
   on all three. The repo keeps placeholders on purpose: do not commit real values.
3. Flash one sketch per board.
4. Calibrate on the dashboard's Test tab: each ultrasonic sensor's distance in mm at 0 % and 100 % goes into
   `LEVEL_EMPTY_MM` / `LEVEL_FULL_MM` (Node 1) and `CUP_EMPTY_MM` / `CUP_FULL_MM` (Node 3); each pump's
   measured mL per second goes into `FLOW_ML_PER_S`.

**Calibration status (TODO):** the level sensors are HC-SR04 ultrasonics (the strip sensors drifted and were
dropped). On the bench the plain speed of sound matched a ruler within 0.05 in, so each sensor needs only its
distance at 0 % and 100 %. Node 3's cup is done (empty 108 mm, full = 3 in of liquid, stop at 90 %). Node 1's
reservoir values are **placeholders** until those sensors are mounted. `FLOW_ML_PER_S` is still the default
20 mL/s for every pump. Node 1 prints `levels mm=` and Node 3 `cup mm=` on serial once a second.

To change the page, edit `dashboard_src/dashboard.html` and run `python3 dashboard_src/build_assets.py`.
The script also copies the shared `barista_*.h` headers into each sketch folder.

<sub>From [README.md](https://github.com/bash-y/mesh-barista/blob/main/README.md). Edit it there, not here.</sub>

## How to work on the hardware

**Board:** generic ESP32 Dev Module, FQBN `esp32:esp32:esp32` (core `esp32:esp32` 3.3.x).
Libraries: ArduinoJson 7, Adafruit SSD1306 + GFX (Nodes 2 and 3).

**Shared files:** never edit `barista_mesh.h`, `barista_web.h`, `barista_music.h`, `barista_sonar.h` or `dashboard_html.h`
inside a node folder. Edit the masters in `dashboard_src/` and run `python3 dashboard_src/build_assets.py`,
which copies them into all three sketch folders and regenerates the gzipped page.

**Flashing without committing credentials.** Copy the sketch to a scratch folder, set the Wi-Fi there,
compile and upload from the copy. The repo must keep `CHANGE_ME_SSID` / `CHANGE_ME_PASSWORD`.

```sh
S=/tmp/barista-build; n=node1_pump_station; port=/dev/cu.usbserial-4
mkdir -p "$S" && rm -rf "${S:?}/${n:?}" && cp -R "$n" "$S/"
sed -i '' 's/"CHANGE_ME_SSID"/"Bashy"/; s/"CHANGE_ME_PASSWORD"/""/' "$S/$n/$n.ino"
arduino-cli compile --fqbn esp32:esp32:esp32 "$S/$n"
arduino-cli upload --fqbn esp32:esp32:esp32 -p "$port" --upload-property upload.speed=115200 "$S/$n"
```

The default upload speed failed on Node 3's board on 2026-12-08; 115200 works on all of them (about 60 s).

Ports on the development Mac on 2026-12-08 (late): Node 1 `/dev/cu.usbserial-3`, Node 2 `/dev/cu.usbserial-4`,
Node 3 `/dev/cu.usbserial-0001`. **They change on replug.** Always confirm right before flashing by reading
the port: Node 1 prints `levels ...`, Node 2 the mesh dashboard / `EVENTS:`, Node 3 `cup mm=...`.

**Every flash or reset of Node 1 puts it in SAFE.** Click the joystick (or Acknowledge on the
dashboard) once to leave SAFE.

<sub>From [HANDOFF.md](https://github.com/bash-y/mesh-barista/blob/main/HANDOFF.md). Edit it there, not here.</sub>

Next: [[Hardware and Wiring]], then [[Calibration]].
