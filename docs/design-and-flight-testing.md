# Design and flight testing

## Design evolution

The project used an iterative hybrid airframe combining laser-cut birch plywood and printed mounting components. Early prototypes explored tab-and-slot joints, truss-style arms, landing skids and integration of a camera payload. My control and integration work overlapped with the mechanical interfaces and component retention.

| Stage | Observation | Design response |
| --- | --- | --- |
| Concept and prototype | Packaging and arm length constrained the layout | Refined the assembly in Fusion 360 and checked component fit |
| First flight | Stable initial hover, but the underside battery had insufficient ground clearance; the subsequent impact damaged the frame | Reconsidered landing gear and battery placement, and rebuilt the structure |
| Revised airframe | More robust structure, but assembly fit and local stress concentrations still required attention | Increased plywood thickness from 3 to 4 mm, reviewed motor-mount fit and local geometry |
| Later integration | Battery retention and mount geometry required further iteration | Developed top-mounted retention concepts, checked physical fit and reviewed mounting interfaces |

The design team recorded loose motor mounts and oscillatory behaviour during later tests; a causal link was suspected rather than conclusively demonstrated.

## My technical work

- Configured the flight controller and radio link using Betaflight.
- Checked motor response, receiver channels and flight-mode configuration.
- Developed battery retention and mounting concepts using Fusion 360 and FDM prototypes.
- Contributed to thrust, power and endurance estimates and to experimental verification planning.
- Recorded lessons from flight tests and communicated proposed corrective actions to the team.

## Verification approach

Separate bench integration, controlled flight trials, post-flight inspection and quantitative performance assessment. Do not treat a successful hover as verification of full mission endurance. A configuration change or repaired assembly needs re-verification before subsequent flight.

The team design pack describes preliminary simulation using substitute material properties; those results are not treated as proof of structural margin. The observed flight issues and design responses are reported qualitatively rather than as a validated flight-safety claim.

## Evidence and attribution

Based on the team final design pack (prototype progress, flight test conclusions, performance planning) and my own project experience. Team contributions are acknowledged. Final assessed results and raw performance logs are not included.
