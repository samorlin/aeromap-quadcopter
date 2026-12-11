# AeroMAP Quadcopter | Quadfather

**University of Sheffield · MAC222 Aerospace Design II · 2026**  
**Sam Orlin — Control Lead**

<p align="center"><img src="images/final/assembled.webp" alt="Assembled Quadfather with GoPro payload" width="450"></p>

*Revised physical prototype with top-mounted battery retention and GoPro payload.*

## Project overview

Quadfather was developed by a six-person student team as part of MAC222 Aerospace Design II at the University of Sheffield. The academic design brief simulated an industrial engineering contract for **AeroMAP Ltd, a fictional company** requiring a quadcopter for remote visual inspection. The project involved design, manufacture, integration and flight testing. The team explored a hybrid laser-cut plywood and additively manufactured airframe to balance mass, robustness, manufacturability and component integration.

This repository is a personal engineering portfolio documenting my contribution as Control Lead, alongside selected team engineering artefacts. The aircraft was a collaborative design, not a solo project.

## My contributions

| Area | Work undertaken |
| --- | --- |
| Flight control | Betaflight configuration, radio integration, receiver channel mapping, flight-mode setup and motor-response checks. |
| Electronics integration | Wiring, soldering, bench integration and fault investigation. |
| Mechanical design | Fusion 360 battery retention and mounting iterations; assessment of fit, tolerances, clearances and fastener interfaces. |
| Manufacturing | FDM prototyping, physical fit checks and iterative component redesign. |
| Performance analysis | Hover-thrust and endurance modelling, comparison of electrical power at equivalent thrust and experimental verification planning. |
| Verification | Controlled flight testing, post-flight inspection, failure analysis and corrective design changes. |

## Design, manufacture and iteration

The initial design used laser-cut birch plywood truss arms, printed mounts and landing skids. Initial flight trials demonstrated stable hover but revealed inadequate ground clearance beneath the battery. A crash prompted a revised airframe using thicker plywood and a top-mounted battery-retention concept. Later tests identified further mechanical interface and mounting issues.

The key engineering lesson was the need to validate subsystem interfaces physically, rather than relying on CAD geometry alone, and to distinguish successful hover from full mission verification.

| Early prototype — top | Early prototype — side |
| --- | --- |
| ![Top view of early plywood prototype](images/early-frame-top.jpg) | ![Side view of early prototype](images/early-frame-side.jpg) |

## As-built hardware

| Battery retention and camera interface | Electronics and skid integration |
| --- | --- |
| ![Printed battery cage and GoPro mounting interface](images/final/battery-cage-top.webp) | ![Underside of airframe showing electronics, wiring and landing gear](images/final/underside-electronics.webp) |

[View all nine prototype photographs](images/final/README.md).

### Earlier CAD concept

![Earlier Quadfather CAD assembly](images/quadcopter-cad-render.png)

*Earlier under-frame battery concept, before the retention redesign.*

## Flight-test footage

[Watch the 30-second flight-test preview](flight-tests/flight-test-preview.mp4) or [read the flight-test notes](flight-tests/README.md).

## Explore the repository

| Section | Contents |
| --- | --- |
| [Design and flight testing](docs/design-and-flight-testing.md) | Design evolution, observed issues and corrective actions |
| [Battery retention](docs/battery-retention.md) | Mechanical integration, design decisions and verification |
| [CAD revisions](cad/battery-retention/) | Four native Fusion 360 battery-mount files |
| [Manufacturing](manufacturing/) | Selected original LightBurn plywood frame project |
| [Performance modelling](docs/performance-method.md) | General hover and endurance calculation methodology |
| [Engineering reflections](docs/engineering-reflections.md) | Personal learning and engineering process |
| [Images](images/) | Team CAD render and early/final prototype photographs |
| [Flight-test footage](flight-tests/) | Recorded indoor test footage and context |
| [Asset provenance](assets/README.md) | Source filenames and scope of the selected archive |
| [Intellectual property and attribution](RIGHTS.md) | Project ownership context and permitted use |

## Tools and methods

Fusion 360 · FDM 3D printing · Laser cutting / LightBurn · Betaflight · RC electronics · Engineering calculations · Experimental verification · Iterative design

## Team contributions

Quadfather was developed by Group 15 as a six-person multidisciplinary university team.

| Role | Project responsibility |
| --- | --- |
| Project Management | Planning, coordination, risk management and project delivery |
| Structures | Airframe concepts, structural design and analysis |
| Propulsion | Motor and propeller evaluation and propulsion testing |
| Performance | Mass, endurance and performance assessment |
| Integration | Assembly, subsystem interfaces and manufacturing coordination |
| Control — Sam Orlin | Flight control, electronics integration, battery mounting development and testing |

These describe the team's role allocations, not exclusive ownership of individual tasks. Design, manufacturing and testing involved collaboration across roles. Individual responsibilities are credited by role; this portfolio focuses on my contribution as Control Lead.

## Intellectual property and attribution

This is a University of Sheffield group coursework project for a fictional customer, AeroMAP Ltd. Under the simulated project Statement of Requirement, all project-related intellectual property is assigned to AeroMAP within the academic scenario. The actual rights of the University of Sheffield and other applicable rights holders are reserved.

**All rights reserved. No open-source licence is granted.** The repository is presented for engineering portfolio review, not as a commercial product, an approved manufacturing release or flight-safety certification. Raw performance logs, full assessment submissions and student contact details are not included in the current portfolio.

See [Intellectual property and attribution](RIGHTS.md) for further details.
