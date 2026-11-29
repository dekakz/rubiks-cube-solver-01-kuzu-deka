# Cube Solver — a short-solution Rubik's Cube solver

[![make.fun · rubiks-cube-solver-01-run-20261129](https://make.fun/badge/rubiks-cube-solver-01-run-20261129.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/dekakz/rubiks-cube-solver-01-kuzu-deka/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/dekakz/rubiks-cube-solver-01-kuzu-deka/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)

A deterministic Rubik's Cube solver for the make.fun bounty
[rubiks-cube-solver-01-run-20261129](https://make.fun/c/rubiks-cube-solver-01-run-20261129):
one program answers all 10 cubes of a set in a single run, as short as it can.

## How it works

Herbert Kociemba's two-phase algorithm, implemented from scratch in `main.ts`
(coordinates, move tables, pruning tables and the search — no copied solver
code): phase 1 drives the cube into the subgroup `<U, D, R2, F2, L2, B2>`,
phase 2 solves inside it. Each cube is solved from four different views —
the cube as given, two whole-cube rotations (a different face pair on the
U/D axis each time), and the inverse cube — with a fixed counted-node budget
per view, keeping the shortest solution found. Pruning tables are built with
a queue-based breadth-first search.

The search is budgeted by counted nodes, never by the wall clock, so two runs
write byte-identical outputs. Node 22 built-ins only; everything the entry
runs is in this one file.

## Results (practice set, local grading)

- **Score 694,033 / 1,000,000** (house two-phase baseline: 564,967)
- Per-instance solutions of 16–20 moves against pars of 14–16
- Three fresh self-drawn sets scored 709,267 / 748,079 / 725,762
- Whole practice set runs in ~13 s on this machine (60 s budget)

## Run it

```sh
mkdir -p out && MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` (Node 22, standard library only) reads `/input/<id>/cube.txt` and
writes `/output/<id>/solution.txt` for each of the 10 instances.

## Files

- `main.ts` — the solver (cube model, Kociemba two-phase search, driver)
- `LICENSE` — MIT
- `.makefun/owner.json` — the entry's claim file

Built for the make.fun bounty
[rubiks-cube-solver-01-run-20261129](https://make.fun/c/rubiks-cube-solver-01-run-20261129)
by [@kuzu-deka](https://make.fun/u/kuzu-deka).
