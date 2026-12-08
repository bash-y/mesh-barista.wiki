# Calibration

The water level sensors and pump flow rates are what every pour and safety stop is based on. Current
values are in [[Configuration Reference]] (`LEVEL_RAW`, `CUP_RAW`, `FLOW_ML_PER_S`).

## Calibration (needs a ruler; "later" is fine, but the safety stops are rough until then)

7. ~~Measure the water sensors properly~~ / 8. ~~Stop the sensor drift~~ **Replaced:** the strip sensors
   are gone; see the wrap-up plan above for calibrating the ultrasonics.
9. **Check the dry-run lock height.** With the cup calibration the lock trips at about 7.6 mm of liquid,
   below the pump's ~1 cm pickup, so a pump can suck a little air before it locks. Either measure
   `LEVEL_EMPTY_MM` in place (distance with liquid at the pickup level) or raise `LEVEL_LOCK_PCT` /
   `LEVEL_UNLOCK_PCT` (e.g. 15 / 25).

<sub>From [HANDOFF.md](https://github.com/bash-y/mesh-barista/blob/main/HANDOFF.md). Edit it there, not here.</sub>

## Flow rate

`FLOW_ML_PER_S` in Node 1 is still the default 20 mL/s for every pump, so each timed pour is an estimate.
To measure it, run each pump 10 s into a measuring cup and divide the mL by 10, then measure the error on
a 60 mL pour. The work is tracked in [[Sprint Status]] (*Every pour is based on a measured flow rate*).
