# Mesh Barista

A three-node ESP32 system that pours measured amounts of "coffee", "milk" and "cream" (dyed water) over
an ESP-NOW mesh, with no router, cloud service or API. It is a model of a smart water distribution
system: three reservoirs are the source tanks and the cup is the destination tank. Each node that owns an
actuator makes its own safety decisions, so losing any one node never leaves a pump running.

ENGR 4399 · Cyber-Physical & IoT Systems · Project 2. Team: Sebastian Cadena, Daniel Critchlow Jr.

## Start here

| If you want to… | Read |
| --- | --- |
| Understand how it works | [[System Architecture]] · [[Safety Logic]] |
| Build, wire and flash it | [[Getting Started]] · [[Hardware and Wiring]] · [[Calibration]] |
| Run the demo or order a drink | [[Dashboard and Orders]] |
| Look up a pin, threshold or timing | [[Configuration Reference]] |
| Work on the hardware without breaking it | [[Working on the Hardware]] |
| See what is being worked on | [[Sprint Status]] · [[Roadmap]] · [[Development Workflow]] |
| Pick up the project as the next agent | [[Handoff]] |

## Milestones

| Milestone | Due | Progress (issues) | Issues closed | Story points done | Goal |
| --- | --- | --- | --- | --- | --- |
| [Reliable hardware](https://github.com/bash-y/mesh-barista/milestone/1) | Nov 29, 2026 | `░░░░░░░░░░` 7% | 1 / 15 | 0 / 18 | Sprint 1. Node 1 no longer resets when the cream pump starts, readings stop drifting, the order queue is proven on real hardware, and the known firmware weak spots are fixed. |
| [Measured accuracy](https://github.com/bash-y/mesh-barista/milestone/2) | Dec 06, 2026 | `█░░░░░░░░░` 15% | 2 / 13 | 0 / 14 | Sprint 2. Every pour and safety stop is based on measured numbers: pump flow rates, pour error, and ruler-calibrated level sensors. Docs match the hardware. |
| [Next-version design](https://github.com/bash-y/mesh-barista/milestone/3) | Dec 13, 2026 | `░░░░░░░░░░` 0% | 0 / 13 | 0 / 16 | Sprint 2. Design work for the next version, from Dr. Okan's feedback at the Nov 12 presentation: accuracy across liquids, materials, pumps, weight sensing, and the accessory product direction. |

## Documents

- [Presentation (PDF)](https://github.com/bash-y/mesh-barista/blob/main/docs/Mesh-Barista-Presentation.pdf)
- [Wiring guide (PDF)](https://github.com/bash-y/mesh-barista/blob/main/Mesh-Barista-Wiring-Guide.pdf)
- [Source code](https://github.com/bash-y/mesh-barista)
