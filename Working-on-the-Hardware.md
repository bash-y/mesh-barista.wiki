# Working on the Hardware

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

## Traps we already fell into

- **Opening a serial port resets the board on this Mac**, even with DTR/RTS set false. Reading Node 1
  or 3 can briefly drop them; reading Node 1 resets it into SAFE and **empties the order queue**.
- **The USB serial driver sometimes repeats the last line thousands of times** (looks like a board
  spamming one message at an impossible rate). It is the driver, not the firmware. When reading with
  pyserial, discard any `read()` that returns more than ~2000 bytes and keep reading.
- **A port can get stuck** (`termios.error: (22, 'Invalid argument')`). Unplug and replug the board.
- **GPIO 34 on Node 2's board reads ~0 V** even with nothing attached; that is why the joystick X
  moved to GPIO 32. Don't move it back.
- **Building the PDFs needs Python 3.12+ with Playwright**, and the system `python3` is 3.9. Make a venv:
  `/opt/homebrew/bin/python3.12 -m venv /tmp/pyvenv && /tmp/pyvenv/bin/pip install playwright qrcode`.
- **Wi-Fi password must be 0 or 8+ characters.** 1-7 characters and the access point never starts
  (ESP-NOW still works, the dashboard doesn't).

<sub>From [HANDOFF.md](https://github.com/bash-y/mesh-barista/blob/main/HANDOFF.md). Edit it there, not here.</sub>

## Building the docs

```sh
CHROME="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" /tmp/pyvenv/bin/python docs/build_wiring_pdf.py
CHROME="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" /tmp/pyvenv/bin/python docs/build_presentation.py
```

The presentation loads its fonts from Google Fonts, so it needs internet. Its placeholders and the
QR code's Wi-Fi name are constants at the top of `docs/build_presentation.py`.

<sub>From [HANDOFF.md](https://github.com/bash-y/mesh-barista/blob/main/HANDOFF.md). Edit it there, not here.</sub>
