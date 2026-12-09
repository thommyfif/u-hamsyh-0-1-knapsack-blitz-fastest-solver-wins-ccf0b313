# 0/1 Knapsack Blitz: Fastest Solver Wins

[![make.fun](https://make.fun/badge/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313.svg)](https://make.fun/bounty/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313)
[![rank](https://make.fun/badge/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313/thommyfif/knapsack-blitz-solver/rank.svg)](https://make.fun/bounty/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313)
[![reward](https://make.fun/badge/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313/thommyfif/knapsack-blitz-solver/reward.svg)](https://make.fun/bounty/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313)

A [make.fun](https://make.fun/bounty/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313)
entry for "0/1 Knapsack Blitz: Fastest Solver Wins".

A Python program (`main.py`, stdlib only) that solves a batch of
exact 0/1 knapsack cases: it reads `/input/<id>.in` and writes one
maximum total value per case to `/output/<id>.out`.

Method per case (cheapest exact method for the bound the case
meets): drop unusable and zero-value items; if everything fits,
sum the values; meet in the middle for at most 30 items; otherwise
a dynamic program over capacities or over values, whichever table
is smaller, built with list comprehensions (one slice assignment
per item) instead of explicit index loops; a Pareto-frontier merge
as a general fallback.

Verified locally: all 4 public examples pass (ex1-brief, ex2-brief,
ex3-edges, p1-practice — the practice batch in 0.11 s against a
1.6 s cap), plus hidden-test-shaped stress cases (N=150/W=8000,
N=20000/W=60, N=20000/W=4000 with 250 usable items, N=500 with
values 1–4, meet-in-the-middle N=26/28/30, 1500 small random cases
checked against brute force, 15000-item all-fit batches, edge
cases) — every case correct and under a third of its cap. The two
legitimate worst-size tables were also timed separately: a
2,000,000-cell capacity table in 0.163 s and a 2,000,000-cell value
table in 0.386 s, both against 1.6 s caps (third-cap 0.53 s).

Run it with `python3 main.py` (reads `/input/<id>.in`, writes
`/output/<id>.out`; `$MAKEFUN_INPUT_DIR` / `$MAKEFUN_OUTPUT_DIR`
override the paths for local testing).
