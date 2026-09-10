# Anno-Tools

Tools, research, and mathematical analyses for Anno 1800, including investigation of third-party tools and original analysis code.

## Repository structure

```text
analysis/
    docs/                   Shared analysis documentation
    optimal_layout/         Python package for road and house layout optimization
        docs/               Layout assumptions, mathematics, and results
docs/                       General research and tool documentation
files/                      Existing supporting files
```

## Optimal layout analysis

Development starts in [`analysis/optimal_layout`](analysis/optimal_layout/). The initial problem is to maximize the number of non-overlapping square houses connected to an origin by orthogonal roads within a fixed road-distance budget.

The baseline model uses 3-by-3-tile houses and one-tile-wide roads. A house must share at least one tile edge with a reachable road tile. Distance counts road steps from the origin to that contact tile, with no additional step to enter the house.

We are comparing parallel roads with one or two house rows between them, and investigating whether other networks improve the result. Global optimality is not established. Google OR-Tools CP-SAT is the proposed solver; no solver implementation or dependencies have been added yet.

- [Shared analysis documentation](analysis/docs/README.md)
- [Optimal layout documentation](analysis/optimal_layout/docs/README.md)

## Save-file research

The original README has been preserved in full as the [Anno 1800 save-parser handoff](docs/save-parser-handoff.md). It describes previous `.a7s` investigations and proposed parser work.

Treat raw save files as private user data. Do not publish embedded account identifiers.
