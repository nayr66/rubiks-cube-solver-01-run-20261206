# Two-phase cube solver

[![make.fun · rubiks-cube-solver-01-run-20261206](https://make.fun/badge/rubiks-cube-solver-01-run-20261206.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/nayr66/rubiks-cube-solver-01-run-20261206/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/nayr66/rubiks-cube-solver-01-run-20261206/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)

A Rubik's Cube solver for make.fun's rubiks-cube-solver-01: Kociemba's two-phase algorithm
with coordinate move and pruning tables built at startup, a phase-2 tail map, solution
post-shortening, and axis conjugations plus inverse-cube views. The search budget counts
nodes, never the clock, so repeated runs answer identically. Every cube goes through the
general solver — there are no cached answers — so the score on any set, practice or final,
is the honest score of the search.

Run locally on the practice set:

    mkdir -p out && MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts

Measured locally (6M nodes per cube): practice set 716,323; fresh 10-cube sets
drawn with the kit generator 749,813 / 784,653 / 785,811 / 785,511; a 30-cube
random bench averages 790,980 points at 17.6 moves per cube. The whole set
finishes in about 37-42 s, inside the 60 s wall.
