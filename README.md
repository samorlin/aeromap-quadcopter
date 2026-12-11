# AeroMAP Quadcopter | Quadfather

**University of Sheffield · MAC222 Aerospace Design II · 2026**  
**Sam Orlin — Control Lead**

<p align="center"><img src="images/final/assembled.webp" alt="Assembled Quadfather with GoPro payload" width="450"></p>

*Revised physical prototype with top-mounted battery retention and GoPro payload.*

## Project overview

Quadfather was a multidisciplinary university engineering project to design, manufacture, integrate and flight-test a quadcopter for a remote visual inspection application. The team explored a hybrid laser-cut plywood and additively manufactured airframe to balance mass, robustness, manufacturability and component integration.

This repository is a personal engineering portfolio documenting my contribution as Control Lead, alongside selected team artifacts. The aircraft was a collaborative design, not a solo project.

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

[Watch the 30-second flight-test preview](flight-tests/flight-test-preview.mp4) or [view the full-length recording information](flight-tests/README.md).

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
| [Flight-test footage](flight-tests/) | Recorded indoor test footage and full-length viewing copy link |
| [Asset provenance](assets/README.md) | Source filenames and scope of the selected archive |
| [Publication checklist](docs/publication-checklist.md) | Remaining approval and review checks |

## Public portfolio preparation

A separate, clean-history recruiter-facing repository is planned. See the [public portfolio draft](docs/public-portfolio-draft.md). This private archive retains original CAD, manufacturing files and test media; publication is subject to assessment completion and explicit permissions.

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

These describe the team's role allocations, not exclusive ownership of individual tasks. Design, manufacturing and testing involved collaboration across roles. Teammates will be named in the public version where they agree to the attribution.

## Attribution and permissions

This was a collaborative academic project. Contributions of the structures, propulsion, performance, integration and project management team members are acknowledged. Selected artifacts were copied with the account owner's authorization into this private portfolio repository. Original project files remain in the team's Drive.

**All rights reserved by the respective rights holders. No open-source licence is granted.** This material is for engineering portfolio review, not a manufacturing release or flight-safety approval. Any reuse beyond applicable law or GitHub's platform terms requires permission from the relevant rights holders. Raw performance logs, full assessment submissions and student identifiers have not been deliberately included. Further distribution, public visibility and licensing require confirmation of the relevant project, sponsor, team and university permissions.
