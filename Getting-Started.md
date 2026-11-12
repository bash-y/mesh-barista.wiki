# Getting Started

## Build

1. Arduino IDE with the ESP32 board package. Libraries: ArduinoJson; Adafruit SSD1306 and Adafruit GFX
   for Nodes 2 and 3.
2. Open each `nodeN_*/nodeN_*.ino` and set `MESH_SSID` and `MESH_PASSWORD` (8+ characters), the same
   on all three. The repo keeps placeholders on purpose: do not commit real values.
3. Flash one sketch per board.
4. Calibrate on the dashboard's Test tab: sensor raw values dry and full go into `LEVEL_RAW_*`
   (Node 1) and `CUP_RAW_*` (Node 3); each pump's measured mL per second goes into `FLOW_ML_PER_S`.

**Calibration status (TODO):** the water sensor values in `LEVEL_RAW` (Node 1) and `CUP_RAW` (Node 3)
are mostly **estimates**. Only the reservoirs at the pump's empty point (~1 cm) and the cup dry and at
4.25 cm were measured; the rest follow the usual curve of these strip sensors. The sensors also drift
by 50-100 counts over minutes. Until every point is measured with a ruler, treat the dry-run lock and
the 90 % cup stop as rough backstops: the timed pour is what limits each drink. `FLOW_ML_PER_S` is
also still the default 20 mL/s for every pump. Node 1 prints `levels raw=` and Node 3 `cup raw=` on
serial once a second for calibrating.

To change the page, edit `dashboard_src/dashboard.html` and run `python3 dashboard_src/build_assets.py`.
The script also copies `barista_mesh.h` and `barista_web.h` into each sketch folder.

<sub>From [README.md](https://github.com/bash-y/mesh-barista/blob/main/README.md). Edit it there, not here.</sub>

## How to work on the hardware

**Board:** generic ESP32 Dev Module, FQBN `esp32:esp32:esp32` (core `esp32:esp32` 3.3.x).
Libraries: ArduinoJson 7, Adafruit SSD1306 + GFX (Nodes 2 and 3).

**Shared files:** never edit `barista_mesh.h`, `barista_web.h`, `barista_music.h` or `dashboard_html.h`
inside a node folder. Edit the masters in `dashboard_src/` and run `python3 dashboard_src/build_assets.py`,
which copies them into all three sketch folders and regenerates the gzipped page.

**Flashing without committing credentials.** Copy the sketch to a scratch folder, set the Wi-Fi there,
compile and upload from the copy. The repo must keep `CHANGE_ME_SSID` / `CHANGE_ME_PASSWORD`.

```sh
S=/tmp/barista-build; n=node1_pump_station; port=/dev/cu.usbserial-4
mkdir -p "$S" && rm -rf "${S:?}/${n:?}" && cp -R "$n" "$S/"
sed -i '' 's/"CHANGE_ME_SSID"/"Bashy"/; s/"CHANGE_ME_PASSWORD"/""/' "$S/$n/$n.ino"
arduino-cli compile --fqbn esp32:esp32:esp32 --upload -p "$port" "$S/$n"
```

Ports on the development Mac last time: Node 1 `/dev/cu.usbserial-4`, Node 2 `/dev/cu.usbserial-3`,
Node 3 `/dev/cu.usbserial-0001`. They can change on replug: check with `ls /dev/cu.usbserial-*` and
confirm by reading the boot line (`ESP-NOW up on channel 1, node N`).

**Every flash or reset of Node 1 puts it in SAFE.** Click the joystick (or Acknowledge on the
dashboard) once to leave SAFE.

<sub>From [HANDOFF.md](https://github.com/bash-y/mesh-barista/blob/main/HANDOFF.md). Edit it there, not here.</sub>

Next: [[Hardware and Wiring]], then [[Calibration]].
