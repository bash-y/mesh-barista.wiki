# Configuration Reference

Every top-level setting in the three sketches and the shared mesh code, generated from the source on
each build. Click a line number to see it in context. To change a value, edit the sketch and reflash
that node (see [[Getting Started]]).

### Node 1 · Pump station

`node1_pump_station/node1_pump_station.ino`

| Setting | Value | Note | Line |
| --- | --- | --- | --- |
| `MESH_SSID` | `"CHANGE_ME_SSID"` |  | [20](https://github.com/bash-y/mesh-barista/blob/main/node1_pump_station/node1_pump_station.ino#L20) |
| `MESH_PASSWORD` | `"CHANGE_ME_PASSWORD"` |  | [21](https://github.com/bash-y/mesh-barista/blob/main/node1_pump_station/node1_pump_station.ino#L21) |
| `NODE_ID` | `1` |  | [23](https://github.com/bash-y/mesh-barista/blob/main/node1_pump_station/node1_pump_station.ino#L23) |
| `ZONE` | `"pump station"` |  | [24](https://github.com/bash-y/mesh-barista/blob/main/node1_pump_station/node1_pump_station.ino#L24) |
| `ING` | `{"coffee", "milk", "cream"}` |  | [25](https://github.com/bash-y/mesh-barista/blob/main/node1_pump_station/node1_pump_station.ino#L25) |
| `RELAY_PIN` | `{25, 26, 27}` | 10k pull-downs keep them LOW while the ESP32 resets | [28](https://github.com/bash-y/mesh-barista/blob/main/node1_pump_station/node1_pump_station.ino#L28) |
| `RELAY_ON` | `HIGH` | HIGH for active-HIGH relay modules (jumper on H). If a relay clicks | [29](https://github.com/bash-y/mesh-barista/blob/main/node1_pump_station/node1_pump_station.ino#L29) |
| `LEVEL_TRIG` | `{18, 19, 23}` | HC-SR04 per reservoir (coffee, milk, cream), see barista_sonar.h | [31](https://github.com/bash-y/mesh-barista/blob/main/node1_pump_station/node1_pump_station.ino#L31) |
| `LEVEL_ECHO` | `{32, 33, 34}` | 34 is input-only, fine for Echo | [32](https://github.com/bash-y/mesh-barista/blob/main/node1_pump_station/node1_pump_station.ino#L32) |
| `BUZZER_PIN` | `13` |  | [33](https://github.com/bash-y/mesh-barista/blob/main/node1_pump_station/node1_pump_station.ino#L33) |
| `BUZZER_ON` | `LOW` | idle level is the opposite, so no current flows while silent | [34](https://github.com/bash-y/mesh-barista/blob/main/node1_pump_station/node1_pump_station.ino#L34) |
| `ALARM_HZ` | `2700` | passive buzzer: alarm and test beeps are a tone at this pitch | [35](https://github.com/bash-y/mesh-barista/blob/main/node1_pump_station/node1_pump_station.ino#L35) |
| `POUR_SOUND` | `POUR_GURGLE` | while a pump runs: a coffee machine gurgle, or the walking | [37](https://github.com/bash-y/mesh-barista/blob/main/node1_pump_station/node1_pump_station.ino#L37) |
| `FLOW_ML_PER_S` | `{20.0, 20.0, 20.0}` | calibrate: run each pump 10 s into a measuring cup, mL / 10 | [41](https://github.com/bash-y/mesh-barista/blob/main/node1_pump_station/node1_pump_station.ino#L41) |
| `LEVEL_EMPTY_MM` | `{108, 108, 108}` | coffee, milk, cream | [51](https://github.com/bash-y/mesh-barista/blob/main/node1_pump_station/node1_pump_station.ino#L51) |
| `LEVEL_FULL_MM` | `{ 32,  32,  32}` |  | [52](https://github.com/bash-y/mesh-barista/blob/main/node1_pump_station/node1_pump_station.ino#L52) |
| `LEVEL_RANK` | `3` | 2nd longest of 5 pings: a stray echo can make a reservoir look emptier | [53](https://github.com/bash-y/mesh-barista/blob/main/node1_pump_station/node1_pump_station.ino#L53) |
| `LEVEL_LOCK_PCT` | `10` | below: that pump is locked (dry-run protection) | [55](https://github.com/bash-y/mesh-barista/blob/main/node1_pump_station/node1_pump_station.ino#L55) |
| `LEVEL_UNLOCK_PCT` | `20` | must refill above this to unlock (hysteresis, no relay chatter) | [56](https://github.com/bash-y/mesh-barista/blob/main/node1_pump_station/node1_pump_station.ino#L56) |
| `LEVEL_UNLOCK_MS` | `1000` | ...and stay above it this long: one stray echo can't unlock a dry pump | [57](https://github.com/bash-y/mesh-barista/blob/main/node1_pump_station/node1_pump_station.ino#L57) |
| `CUP_FULL_PCT` | `90` | Node 3 cup reading that stops the pump | [58](https://github.com/bash-y/mesh-barista/blob/main/node1_pump_station/node1_pump_station.ino#L58) |
| `MAX_POUR_ML` | `300` | reject orders bigger than the cup | [59](https://github.com/bash-y/mesh-barista/blob/main/node1_pump_station/node1_pump_station.ino#L59) |
| `HEARTBEAT_MS` | `1000` |  | [60](https://github.com/bash-y/mesh-barista/blob/main/node1_pump_station/node1_pump_station.ino#L60) |
| `WATCHDOG_MS` | `3000` | loop() frozen this long -> reset, relays off (same as LOST_MS) | [61](https://github.com/bash-y/mesh-barista/blob/main/node1_pump_station/node1_pump_station.ino#L61) |
| `LOST_MS` | `3000` | 3 missed heartbeats, direct or relayed | [62](https://github.com/bash-y/mesh-barista/blob/main/node1_pump_station/node1_pump_station.ino#L62) |
| `CUP_STALE_MS` | `1500` | never pour blind longer than this (Node 3 sends 4x/s while pouring) | [63](https://github.com/bash-y/mesh-barista/blob/main/node1_pump_station/node1_pump_station.ino#L63) |
| `STATE_NAME` | `{"NORMAL", "DEGRADED", "SAFE"}` |  | [66](https://github.com/bash-y/mesh-barista/blob/main/node1_pump_station/node1_pump_station.ino#L66) |
| `QUEUE_MAX` | `7` | the queue message must fit one ESP-NOW frame (250 bytes) | [94](https://github.com/bash-y/mesh-barista/blob/main/node1_pump_station/node1_pump_station.ino#L94) |
| `STEP_GAP_MS` | `400` | pause between a drink's ingredients | [95](https://github.com/bash-y/mesh-barista/blob/main/node1_pump_station/node1_pump_station.ino#L95) |

### Node 2 · Control center

`node2_control_center/node2_control_center.ino`

| Setting | Value | Note | Line |
| --- | --- | --- | --- |
| `MESH_SSID` | `"CHANGE_ME_SSID"` |  | [21](https://github.com/bash-y/mesh-barista/blob/main/node2_control_center/node2_control_center.ino#L21) |
| `MESH_PASSWORD` | `"CHANGE_ME_PASSWORD"` |  | [22](https://github.com/bash-y/mesh-barista/blob/main/node2_control_center/node2_control_center.ino#L22) |
| `NODE_ID` | `2` |  | [24](https://github.com/bash-y/mesh-barista/blob/main/node2_control_center/node2_control_center.ino#L24) |
| `ZONE` | `"control"` |  | [25](https://github.com/bash-y/mesh-barista/blob/main/node2_control_center/node2_control_center.ino#L25) |
| `ING` | `{"coffee", "milk", "cream"}` |  | [26](https://github.com/bash-y/mesh-barista/blob/main/node2_control_center/node2_control_center.ino#L26) |
| `JOY_X_PIN` | `32` | ADC1 only: ADC2 reads garbage while the mesh radio is on | [29](https://github.com/bash-y/mesh-barista/blob/main/node2_control_center/node2_control_center.ino#L29) |
| `JOY_Y_PIN` | `35` |  | [30](https://github.com/bash-y/mesh-barista/blob/main/node2_control_center/node2_control_center.ino#L30) |
| `JOY_SW_PIN` | `27` | LOW when pressed | [31](https://github.com/bash-y/mesh-barista/blob/main/node2_control_center/node2_control_center.ino#L31) |
| `BUZZER_PIN` | `25` |  | [32](https://github.com/bash-y/mesh-barista/blob/main/node2_control_center/node2_control_center.ino#L32) |
| `BUZZER_ON` | `LOW` | idle level is the opposite, so no current flows while silent | [33](https://github.com/bash-y/mesh-barista/blob/main/node2_control_center/node2_control_center.ino#L33) |
| `ALARM_HZ` | `2700` | passive buzzer: alarm and test beeps are a tone at this pitch | [34](https://github.com/bash-y/mesh-barista/blob/main/node2_control_center/node2_control_center.ino#L34) |
| `MUSIC_ON` | `true` | melody while a pump runs, a "drink ready" phrase after, boot chime | [35](https://github.com/bash-y/mesh-barista/blob/main/node2_control_center/node2_control_center.ino#L35) |
| `JOY_PUSH` | `700, JOY_REST = 300` | a push = this far from the resting value; back within REST re-arms | [38](https://github.com/bash-y/mesh-barista/blob/main/node2_control_center/node2_control_center.ino#L38) |
| `ML_STEP` | `10, ML_MIN = 10, ML_MAX = 240` |  | [40](https://github.com/bash-y/mesh-barista/blob/main/node2_control_center/node2_control_center.ino#L40) |
| `HEARTBEAT_MS` | `1000` |  | [41](https://github.com/bash-y/mesh-barista/blob/main/node2_control_center/node2_control_center.ino#L41) |
| `LOST_MS` | `3000` | 3 missed heartbeats, direct or relayed | [42](https://github.com/bash-y/mesh-barista/blob/main/node2_control_center/node2_control_center.ino#L42) |

### Node 3 · Output

`node3_output/node3_output.ino`

| Setting | Value | Note | Line |
| --- | --- | --- | --- |
| `MESH_SSID` | `"CHANGE_ME_SSID"` |  | [19](https://github.com/bash-y/mesh-barista/blob/main/node3_output/node3_output.ino#L19) |
| `MESH_PASSWORD` | `"CHANGE_ME_PASSWORD"` |  | [20](https://github.com/bash-y/mesh-barista/blob/main/node3_output/node3_output.ino#L20) |
| `NODE_ID` | `3` |  | [22](https://github.com/bash-y/mesh-barista/blob/main/node3_output/node3_output.ino#L22) |
| `ZONE` | `"output"` |  | [23](https://github.com/bash-y/mesh-barista/blob/main/node3_output/node3_output.ino#L23) |
| `ING` | `{"coffee", "milk", "cream"}` |  | [24](https://github.com/bash-y/mesh-barista/blob/main/node3_output/node3_output.ino#L24) |
| `CUP_TRIG` | `18` | HC-SR04 above the cup, see barista_sonar.h | [27](https://github.com/bash-y/mesh-barista/blob/main/node3_output/node3_output.ino#L27) |
| `CUP_ECHO` | `32` |  | [28](https://github.com/bash-y/mesh-barista/blob/main/node3_output/node3_output.ino#L28) |
| `RGB_PIN` | `{25, 26, 27}` | R, G, B of a common-anode LED (V pin on 3V3): LOW = on | [29](https://github.com/bash-y/mesh-barista/blob/main/node3_output/node3_output.ino#L29) |
| `CUP_EMPTY_MM` | `108` |  | [40](https://github.com/bash-y/mesh-barista/blob/main/node3_output/node3_output.ino#L40) |
| `CUP_FULL_MM` | `32` |  | [41](https://github.com/bash-y/mesh-barista/blob/main/node3_output/node3_output.ino#L41) |
| `CUP_RANK` | `1` | 2nd shortest of 5 pings: a stray echo can make the cup look fuller | [42](https://github.com/bash-y/mesh-barista/blob/main/node3_output/node3_output.ino#L42) |
| `HEARTBEAT_MS` | `1000` |  | [44](https://github.com/bash-y/mesh-barista/blob/main/node3_output/node3_output.ino#L44) |
| `FAST_MS` | `250` | while a pump runs, Node 1 needs a fresh cup level | [45](https://github.com/bash-y/mesh-barista/blob/main/node3_output/node3_output.ino#L45) |
| `LOST_MS` | `3000` | 3 missed heartbeats, direct or relayed | [46](https://github.com/bash-y/mesh-barista/blob/main/node3_output/node3_output.ino#L46) |

### Mesh (all nodes)

`dashboard_src/barista_mesh.h`

| Setting | Value | Note | Line |
| --- | --- | --- | --- |
| `MESH_CHANNEL` | `1` | all three nodes, and their access points, must match | [24](https://github.com/bash-y/mesh-barista/blob/main/dashboard_src/barista_mesh.h#L24) |
| `MESH_MAX` | `250` | ESP-NOW's payload limit | [25](https://github.com/bash-y/mesh-barista/blob/main/dashboard_src/barista_mesh.h#L25) |
| `LINK_FORGET_MS` | `3000` | a path not heard for this long is no longer current (matches LOST_MS) | [26](https://github.com/bash-y/mesh-barista/blob/main/dashboard_src/barista_mesh.h#L26) |
| `MESH_BCAST` | `{0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF}` |  | [28](https://github.com/bash-y/mesh-barista/blob/main/dashboard_src/barista_mesh.h#L28) |
| `MESH_Q` | `16` |  | [47](https://github.com/bash-y/mesh-barista/blob/main/dashboard_src/barista_mesh.h#L47) |
