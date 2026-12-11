# Performance modelling approach

The design used mass, thrust and electrical power estimates to compare candidate configurations. The following relationships describe the general calculation method; they are not the project's final measured performance data.

For a level hover with four equally loaded motors:

- Total required thrust: T = m g.
- Required thrust per motor: T_motor = m g / 4.
- Electrical power: P_total = 4 P_motor + P_aux.
- Usable battery energy: E_usable = C_Ah × V_avg × usable_fraction.
- Idealised endurance in minutes: t = 60 E_usable / P_total.

The important experimental comparison is electrical power at a common required thrust, rather than at a common throttle command. Peak thrust is a separate measure of control authority.

The estimates depend on actual mass, battery voltage under load, usable energy, propeller and motor combination, and operating conditions. A full mission can differ substantially from an idealised hover; predicted endurance should be checked against a timed test.

The project design pack records discrepancies between test datasets. The appropriate response is to reconcile test conditions and repeat comparable measurements, rather than selecting the more favourable dataset.
