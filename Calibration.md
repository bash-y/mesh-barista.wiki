# Calibration

The water level sensors and pump flow rates are what every pour and safety stop is based on. Current
values are in [[Configuration Reference]] (`LEVEL_RAW`, `CUP_RAW`, `FLOW_ML_PER_S`).

## Calibration (needs a ruler; "later" is fine, but the safety stops are rough until then)

7. **Measure the water sensors properly.** Values are marked `TODO(calibration)` in both sketches.
   Raw values: dashboard Test tab, or serial (`levels raw=` on Node 1, `cup raw=` on Node 3, once a second).
   - Reservoirs (`LEVEL_RAW` in Node 1, one row each): sensor stands on the bottom, strips reach 5.1 cm.
     0 % = the level a pump stops pulling (~1.0 cm), then 2.5, 3.8, 5.1 cm. Only the 0 % column is real.
   - Cup (`CUP_RAW` in Node 3): strips' top is 3 cm below the lip and is the "full" line (100 %).
     Points: dry, 3.4, 4.6, 5.9, 7.2, 8.4 cm from the inside bottom. Measured so far: dry = 138,
     4.25 cm = 1054. The rest are estimates.
   - Each row must strictly increase. `CUP_PCT` / `LEVEL_PCT` hold the matching percentages.
8. **Stop the sensor drift first (recommended).** Readings drift 50-100 counts over minutes (the milk
   sensor went 1266 -> 1168 at a constant level; the cup read lower with more water). That is as big as
   the whole useful range near full, so the 90 % cup stop and 10 % dry-run lock are only rough backstops.
   Likely cause: the strips corrode/polarise because they are powered all the time. Fix: power each
   sensor's + pin from a spare GPIO, switch it on ~10 ms before reading, off after. Needs free pins and a
   wiring change on Nodes 1 and 3, then recalibrate.
9. **Check the dry-run lock height.** The lock trips at 10 % of the usable depth (~1.4 cm). If a pump's
   intake sits higher, raise `LEVEL_LOCK_PCT` / `LEVEL_UNLOCK_PCT`.

<sub>From [HANDOFF.md](https://github.com/bash-y/mesh-barista/blob/main/HANDOFF.md). Edit it there, not here.</sub>

## Flow rate

`FLOW_ML_PER_S` in Node 1 is still the default 20 mL/s for every pump, so each timed pour is an estimate.
To measure it, run each pump 10 s into a measuring cup and divide the mL by 10, then measure the error on
a 60 mL pour. The work is tracked in [[Sprint Status]] (*Every pour is based on a measured flow rate*).
