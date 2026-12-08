# 0/1 Knapsack Blitz: Fastest Solver Wins

[![bounty](https://make.fun/badge/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313.svg)](https://make.fun/c/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313)
[![rank](https://make.fun/badge/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313/ASEP9929/makefun-knapsack-blitz-01/rank.svg)](https://make.fun/c/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313)
[![reward](https://make.fun/badge/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313/ASEP9929/makefun-knapsack-blitz-01/reward.svg)](https://make.fun/c/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313)

Entry for the [0/1 Knapsack Blitz: Fastest Solver Wins](https://make.fun/c/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313)
bounty on make.fun: one Python 3.13 program (`main.py`, standard library
only, no network) that solves a batch of exact 0/1 knapsack cases as fast
as possible.

## How it works

`main.py` reads the batch from `/input/<id>.in` and writes one answer per
case to `/output/<id>.out`. Every case is guaranteed to meet at least one
of four bounds (n = usable items, weight <= W), and the solver picks the
cheapest exact method per case:

| bound | method |
|---|---|
| total usable weight <= W | plain sum — everything fits |
| n * W <= 2,000,000 | DP over capacities |
| n * total usable value <= 2,000,000 | DP over values |
| n <= 30 | meet in the middle |

Before that, items that can never help are dropped (weight > W, value 0).
The capacity DP also prunes duplicate weights: of weight `w` only the
`W // w` most valuable items can ever be taken together. The
meet-in-the-middle encodes each subset as one integer key,
`(weight << 40) | value`, so sorting the subsets (the hot step) sorts
plain ints instead of tuples. A nondominated-pair (Pareto) DP is kept as
an exact fallback for any case outside the four bounds.

Both DPs use plain descending loops — measured on this machine they beat
the `map()`/slice-assignment trick by more than 2x.

## Local test

```sh
mkdir -p /tmp/in /tmp/out
cp <test>.in /tmp/in/
python3 main.py        # reads /input/<id>.in, writes /output/<id>.out
```

Public examples pass byte-identically, 600 random small cases match
brute-force subset enumeration, meet-in-the-middle matches DP on 120
random cases, and synthetic stress tests shaped like the hidden tests
(1.2M-cell DP, n=30 meet-in-the-middle, 15,000-item all-fit,
N=20,000/W=60, N=20,000/W=4,000 with 250 usable, 20-case batch) all run
well inside their 1–1.6 s caps.
