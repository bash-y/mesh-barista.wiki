# Sprint Status

Read from the GitHub issues, using the UIW-PMD conventions in [[Development Workflow]]. Rebuilt whenever
an issue or milestone changes, and every morning. For the board view, burndown and velocity, use the
[project board](https://github.com/users/JuniorAndChill/projects/3) or the UIW-PMD dashboard.

## Milestones

| Milestone | Due | Progress (issues) | Issues closed | Story points done | Goal |
| --- | --- | --- | --- | --- | --- |
| [Reliable hardware](https://github.com/bash-y/mesh-barista/milestone/1) | Nov 29, 2026 | `░░░░░░░░░░` 6% | 1 / 16 | 0 / 19 | Sprint 1. Node 1 no longer resets when the cream pump starts, readings stop drifting, the order queue is proven on real hardware, and the known firmware weak spots are fixed. |
| [Measured accuracy](https://github.com/bash-y/mesh-barista/milestone/2) | Dec 06, 2026 | `█░░░░░░░░░` 13% | 2 / 15 | 0 / 17 | Sprint 2. Every pour and safety stop is based on measured numbers: pump flow rates, pour error, and ruler-calibrated level sensors. Docs match the hardware. |
| [Next-version design](https://github.com/bash-y/mesh-barista/milestone/3) | Dec 13, 2026 | `░░░░░░░░░░` 0% | 0 / 13 | 0 / 16 | Sprint 2. Design work for the next version, from Dr. Okan's feedback at the Nov 12 presentation: accuracy across liquids, materials, pumps, weight sensing, and the accessory product direction. |

## Stories and tasks


### Reliable hardware · due Nov 29, 2026

⬜ **Node 1 keeps running when the cream pump starts** [#1](https://github.com/bash-y/mesh-barista/issues/1) · 5 pts · 0/3 done · *unassigned*
- ⬜ Task: Find whether the cream pump noise follows the pump or the relay [#12](https://github.com/bash-y/mesh-barista/issues/12) · 1 pt · unassigned
- ⬜ Task: Add noise suppression to the cream pump circuit [#13](https://github.com/bash-y/mesh-barista/issues/13) · 2 pts · unassigned · ⛔ blocked by #12
- ⬜ Task: Run 20 cream pours with no Node 1 restart [#14](https://github.com/bash-y/mesh-barista/issues/14) · 2 pts · unassigned · ⛔ blocked by #13

⬜ **Level sensor readings stay steady over time** [#2](https://github.com/bash-y/mesh-barista/issues/2) · 2 pts · 1/3 done · *unassigned*
- ✅ Task: Power each water sensor from a GPIO, on only while reading [#15](https://github.com/bash-y/mesh-barista/issues/15) · 3 pts · unassigned
- ⬜ Task: Log 10 minutes of ultrasonic readings at a constant level [#16](https://github.com/bash-y/mesh-barista/issues/16) · 1 pt · unassigned
- ⬜ Task: Fit the 5 V to 3.3 V dividers on the four ultrasonic Echo wires [#45](https://github.com/bash-y/mesh-barista/issues/45) · 1 pt · unassigned

⬜ **Orders from phones pour correctly on the real hardware** [#3](https://github.com/bash-y/mesh-barista/issues/3) · 3 pts · 0/2 done · *unassigned*
- ⬜ Task: Dry run the order queue from 2-3 phones [#17](https://github.com/bash-y/mesh-barista/issues/17) · 2 pts · unassigned
- ⬜ Task: Listen to every sound once [#18](https://github.com/bash-y/mesh-barista/issues/18) · 1 pt · unassigned

⬜ **The firmware handles duplicates, slow phones and resets without losing work** [#4](https://github.com/bash-y/mesh-barista/issues/4) · 9 pts · 0/4 done · *unassigned*
- ⬜ Bug: A relayed mesh message can be processed twice [#36](https://github.com/bash-y/mesh-barista/issues/36) · 2 pts · unassigned
- ⬜ Issue: A slow phone can block a node longer than Node 1's watchdog [#37](https://github.com/bash-y/mesh-barista/issues/37) · 2 pts · unassigned
- ⬜ Issue: The order queue is lost when Node 1 resets [#38](https://github.com/bash-y/mesh-barista/issues/38) · 2 pts · unassigned
- ⬜ Bug: The host test harness no longer builds [#41](https://github.com/bash-y/mesh-barista/issues/41) · 3 pts · unassigned

### Measured accuracy · due Dec 06, 2026

⬜ **Every pour is based on a measured flow rate** [#5](https://github.com/bash-y/mesh-barista/issues/5) · 5 pts · 0/3 done · *unassigned*
- ⬜ Task: Measure each pump's flow rate [#19](https://github.com/bash-y/mesh-barista/issues/19) · 2 pts · unassigned
- ⬜ Task: Measure the error on repeated 60 mL pours [#20](https://github.com/bash-y/mesh-barista/issues/20) · 2 pts · unassigned · ⛔ blocked by #19
- ⬜ Task: Put the measured flow rate and pour error on slide 6 [#21](https://github.com/bash-y/mesh-barista/issues/21) · 1 pt · unassigned · ⛔ blocked by #20

⬜ **Level sensors are calibrated with a ruler** [#6](https://github.com/bash-y/mesh-barista/issues/6) · 9 pts · 2/6 done · *unassigned*
- ⬜ Task: Calibrate the reservoir ultrasonics (LEVEL_EMPTY_MM / LEVEL_FULL_MM) [#22](https://github.com/bash-y/mesh-barista/issues/22) · 1 pt · unassigned
- ✅ Task: Calibrate the cup sensor (ultrasonic) [#23](https://github.com/bash-y/mesh-barista/issues/23) · 2 pts · unassigned
- ⬜ Task: Check the dry-run lock height against each pump's intake [#24](https://github.com/bash-y/mesh-barista/issues/24) · 1 pt · unassigned · ⛔ blocked by #22
- ✅ Task: Wire Node 1's reservoir ultrasonic sensors and flash the new firmware [#39](https://github.com/bash-y/mesh-barista/issues/39) · 2 pts · unassigned
- ⬜ Task: Test the ultrasonic cup-full stop end to end [#40](https://github.com/bash-y/mesh-barista/issues/40) · 1 pt · unassigned
- ⬜ Bug: The milk reservoir's ultrasonic sensor gets no echo [#44](https://github.com/bash-y/mesh-barista/issues/44) · 2 pts · unassigned

⬜ **The docs match the hardware** [#7](https://github.com/bash-y/mesh-barista/issues/7) · 3 pts · 0/3 done · *unassigned*
- ⬜ Task: Update the wiring guide PDF [#25](https://github.com/bash-y/mesh-barista/issues/25) · 1 pt · unassigned
- ⬜ Task: Note passive buzzers in the README hardware table [#26](https://github.com/bash-y/mesh-barista/issues/26) · 1 pt · unassigned
- ⬜ Task: Review, export and submit the final report [#46](https://github.com/bash-y/mesh-barista/issues/46) · 1 pt · unassigned

### Next-version design · due Dec 13, 2026

⬜ **Pour accurately across different liquids** [#8](https://github.com/bash-y/mesh-barista/issues/8) · 5 pts · 0/3 done · *unassigned*
- ⬜ Task: Measure flow rate for water and a thicker liquid on the same pump [#27](https://github.com/bash-y/mesh-barista/issues/27) · 2 pts · unassigned
- ⬜ Task: Compare per-liquid calibration with closed-loop flow sensing [#28](https://github.com/bash-y/mesh-barista/issues/28) · 2 pts · unassigned
- ⬜ Task: Set accuracy targets for bartending and dosing use cases [#29](https://github.com/bash-y/mesh-barista/issues/29) · 1 pt · unassigned

⬜ **Choose watertight, food-safe pumps, tubing and containers** [#9](https://github.com/bash-y/mesh-barista/issues/9) · 3 pts · 0/2 done · *unassigned*
- ⬜ Task: Compare pump types for small-volume accuracy [#30](https://github.com/bash-y/mesh-barista/issues/30) · 2 pts · unassigned
- ⬜ Task: Select food-safe tubing, fittings and containers [#31](https://github.com/bash-y/mesh-barista/issues/31) · 1 pt · unassigned

⬜ **Plan accuracy for a pressure-plate (load cell) cup sensor** [#10](https://github.com/bash-y/mesh-barista/issues/10) · 5 pts · 0/2 done · *unassigned*
- ⬜ Task: Write the load cell accuracy plan [#32](https://github.com/bash-y/mesh-barista/issues/32) · 2 pts · unassigned
- ⬜ Task: Prototype a load cell reading under the cup [#33](https://github.com/bash-y/mesh-barista/issues/33) · 3 pts · unassigned · ⛔ blocked by #32

⬜ **Work as an accessory to existing coffee machines** [#11](https://github.com/bash-y/mesh-barista/issues/11) · 3 pts · 0/2 done · *unassigned*
- ⬜ Task: Sketch adapters and couplings for Nespresso and Keurig machines [#34](https://github.com/bash-y/mesh-barista/issues/34) · 2 pts · unassigned
- ⬜ Task: Write up the accessory product direction [#35](https://github.com/bash-y/mesh-barista/issues/35) · 1 pt · unassigned

## Open bugs and issues

- Bug: A relayed mesh message can be processed twice [#36](https://github.com/bash-y/mesh-barista/issues/36)
- Issue: A slow phone can block a node longer than Node 1's watchdog [#37](https://github.com/bash-y/mesh-barista/issues/37)
- Issue: The order queue is lost when Node 1 resets [#38](https://github.com/bash-y/mesh-barista/issues/38)
- Bug: The host test harness no longer builds [#41](https://github.com/bash-y/mesh-barista/issues/41)
- Bug: The milk reservoir's ultrasonic sensor gets no echo [#44](https://github.com/bash-y/mesh-barista/issues/44)
