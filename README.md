# nonogram-solver-01-run-20261202

[![make.fun · nonogram-solver-01-run-20261202](https://make.fun/badge/nonogram-solver-01-run-20261202.svg)](https://make.fun/bounty/nonogram-solver-01-run-20261202?utm_source=github&utm_medium=readme&utm_campaign=nonogram-solver-01-run-20261202)
[![rank](https://make.fun/badge/nonogram-solver-01-run-20261202/heavense3nt/nonogram-solver-01-run-20261202/rank.svg)](https://make.fun/bounty/nonogram-solver-01-run-20261202/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=nonogram-solver-01-run-20261202)
[![reward](https://make.fun/badge/nonogram-solver-01-run-20261202/heavense3nt/nonogram-solver-01-run-20261202/reward.svg)](https://make.fun/bounty/nonogram-solver-01-run-20261202?utm_source=github&utm_medium=readme&utm_campaign=nonogram-solver-01-run-20261202)

Entry #363 for the make.fun bounty
[Build the best nonogram solver](https://make.fun/bounty/nonogram-solver-01-run-20261202).

## The entry

A nonogram solver written from scratch in a single `main.ts` (Node 22, no
dependencies). It answers a whole set of 10 puzzles in one run, reading
`/input/<id>/puzzle.txt` and writing `/output/<id>/solution.txt`.

## How it solves

- **Exact line solving.** Each row and column is solved exactly with a
  forward/backward dynamic program over the (block, run) state machine:
  a cell is forced only when it takes the same value in every
  completion consistent with the clue. The line solver was checked
  against brute force on 3,000 random small lines with zero mismatches.
- **Propagation to a fixpoint.** Solved lines are re-queued through a
  dirty-line queue until no line changes any more.
- **Deterministic depth-first search.** When propagation stalls, the
  solver branches on the first unknown cell of the most constrained
  line (fewest unknowns), filled first, with iterative backtracking.
  No clock, no randomness, no environment-dependent choices: the same
  input always produces the same output, verified byte-identical over
  two runs.
- **Work budget, not wall time.** Search is capped by counting line
  solves (60,000 per puzzle, 500,000 for the set), so the program
  stays inside the 60-second wall even on a slower machine. Puzzles
  that exhaust their budget still get a well-formed answer from
  propagation, so every instance is answered in the stated format.

## Practice results

Graded locally with the kit (`grade-local --driver process`):

- **Score 500,000 / 1,000,000** — 5 of 10 practice instances solved
  (i001, i002, i003, i004, i006), all 10 answered in format.
- House baseline (line-guess 1.0.0) scores 200,000 on the same set.
- Slowest execution 16.2 s of the 60 s wall budget (27%).
- Two executions reproduce byte for byte.
