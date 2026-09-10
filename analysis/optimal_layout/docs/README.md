# Optimal layout

This package will investigate road and house layouts that maximize the number of houses reachable within a road-distance budget.

## Initial assumptions

- Houses occupy non-overlapping 3-by-3 squares of grid tiles.
- Roads occupy individual tiles and connect through shared edges.
- Houses and roads cannot overlap.
- A house is served if at least one tile edge touches a road reachable from the origin within the distance budget.
- Distance is measured along roads, without an additional step into the house. Manhattan distance is a lower bound, attained by the current baseline networks.
- House footprints may extend beyond the distance boundary.
- The current baseline extends upwards from the lowest left-hand road junction, retaining one house row below that road.
- With x houses in the first row, the baseline horizontal road contains 3x - 1 tiles including the origin, giving a distance budget R = 3x - 2.

## Planned work

Compare one and two house rows between parallel roads, then investigate unrestricted layouts, including road endpoints, bends, and staggered houses. Keep the allowed region and boundary conventions explicit when comparing solutions.

Google OR-Tools CP-SAT is the proposed finite-instance solver. Distinguish feasible layouts from proven optima; the two-row construction has not been proved globally optimal.

Code belongs in the parent package directory. Derivations, experiment definitions, and results belong here. No solver code is implemented yet.
