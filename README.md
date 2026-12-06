[![rubiks-cube-solver-01-run-20261206](https://make.fun/badge/rubiks-cube-solver-01-run-20261206.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206) [![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/baladeirax/rubiks-cube-solver-01/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206) [![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/baladeirax/rubiks-cube-solver-01/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)

# Rubik's Cube Solver — make.fun entry

A single-file Node 22 program (`main.ts`, no dependencies, no network) that
solves 10 scrambled 3×3×3 cubes in one run, writing one `solution.txt` per
cube. Built for the make.fun bounty
[rubiks-cube-solver-01-run-20261206](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206).

## How it works

Own reimplementation of a Kociemba two-phase solver, written from scratch:

- **Cube model** — cubie representation (corner/edge permutation and
  orientation), all 18 quarter-turn moves, facelet parsing/rendering.
- **Coordinates** — twist (2,187), flip (2,048), slice position (495) for
  phase 1; corner permutation (40,320), U/D edge permutation (40,320) and
  middle-slice permutation (24) for phase 2. All move tables and BFS pruning
  tables are generated at runtime (~1.5 s), so nothing is shipped as a lookup
  file.
- **Search** — two-phase search with iterative deepening on the phase-1
  depth, and iterative deepening inside phase 2 so each phase-1 prefix gets
  its shortest completion. The search does **not** stop at the first solution
  of ≤22 moves (that is what the house baseline does); it keeps searching
  under a fixed node budget for the shortest solution found, falling back to
  the best solution it has. That is the whole edge over the baseline: same
  solver family, shorter answers.
- **Determinism** — the search is budgeted by node count, never by the wall
  clock, and reads nothing outside `/input` and `/output`. Two runs produce
  byte-identical output.
- **Verification** — every solution is replayed on the scrambled cube
  in-program before it is written; a solution that does not solve is
  discarded and an empty answer is written instead (so the format gate still
  passes).

## Local result (kit practice set, `grade-local`)

- **Score 654,122** — mean 20.0 moves (21, 20, 20, 21, 19, 20, 21, 18, 20, 20).
- House baseline scores **585,405** on the same set (mean 21.5 moves), so this
  entry beats it by **68,717**.
- All 10 instances answered and solved; L1 regrade reproduced byte for byte.
- Two extra sets drawn from the same drand round (different draw indices)
  scored 639,300 and 666,700 — all 20 cubes solved.
- Runtime ~17 s for the whole set (limit 60 s); entry size ~25 KB
  (limit 1 MiB).

## Run it

```
MAKEFUN_INPUT_DIR=<dir with i001..i010/cube.txt> \
MAKEFUN_OUTPUT_DIR=<output dir> \
node main.ts
```

Reads `$MAKEFUN_INPUT_DIR/<id>/cube.txt` (a 54-letter Kociemba facelet
string) and writes `$MAKEFUN_OUTPUT_DIR/<id>/solution.txt` (space-separated
moves, e.g. `R U' F2`).
