# Shortest Path Blitz: exact Dijkstra solver — grouped by source, early stop, packed-int heap

[![make.fun bounty](https://make.fun/badge/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6.svg)](https://make.fun/bounty/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6)
[![rank](https://make.fun/badge/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6/muhamadyusufseptian6-lab/makefun-u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6/rank.svg)](https://make.fun/bounty/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6)
[![reward](https://make.fun/badge/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6/muhamadyusufseptian6-lab/makefun-u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6/reward.svg)](https://make.fun/bounty/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6)

An exact single-source shortest-path solver in Python 3.13, standard
library only, for the [Shortest Path Blitz: Fastest Solver Wins](https://make.fun/bounty/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6)
bounty on make.fun ($2, top 3). It answers up to 50,000 queries on a
directed graph of up to 25,000 nodes and 60,000 edges, with weights from
0 to 10^12 and exact integer answers (paths can pass 2^53, so no floats
anywhere).

## How it works

- **Group queries by source.** Queries sharing a source are answered by
  one Dijkstra run, so the work is per distinct source (at most N), not
  per query. Repeated query pairs cost nothing extra.
- **Early stop.** Each run stops as soon as every target of its source
  is settled; it never searches past the last target asked.
- **Packed-int heap.** Heap entries are single ints `dist * N + node`
  (ordering identical to `(dist, node)` tuples) — cheaper compares and
  no tuple allocation per push. Measured 1.03–1.22× faster than the
  tuple heap on heap-heavy shapes (practice, fan-out, ties, mixed,
  repeated pairs); ~0.9× on a pure long chain, a net win across the
  suite.
- **Cheap resets.** One distance array is reused across sources and
  reset through a touched list, so a source with a small reach never
  pays O(N) to clear it. That is what makes the 291-source test fast.
- **Exactness.** Zero-weight edges, self-loops, parallel edges and
  zero-weight cycles are all handled by plain Dijkstra (weights are
  non-negative); `s == t` answers 0 without any search; unreachable
  targets answer -1.

## Run

`main.py` reads one case per `.in` file from `MAKEFUN_INPUT_DIR`
(default `/input`) and writes the answers to `MAKEFUN_OUTPUT_DIR`
(default `/output`) as `<id>.out`. Standard input is closed and
standard output is not read — the program only reads and writes files.

```sh
MAKEFUN_INPUT_DIR=./in MAKEFUN_OUTPUT_DIR=./out python3 main.py
```

## Verification

- Kit examples: 4/4 pass against the kit's reference outputs
  (`ex1-brief`, `ex2-edges`, `ex3-single`, `p1-practice`).
- 40 further checks pass against an independent reference solver
  (per-query Dijkstra over dicts, a different code path): hand-built
  edge cases (self-loops, parallel edges lightest first/middle/last,
  zero-weight cycles, longer-path-lighter, lightest-first-misses,
  answers of 10^9+1, 2^31, 2×10^13 and past 2^53, disconnected
  graphs, repeated queries) plus generated hidden shapes (random
  sparse, long chain, wide fan-out, repeated pairs, many ties, road
  grid, many sources, mixed).
- Determinism: every case run twice into two temp dirs, outputs
  byte-identical.
- Speed (whole-process wall, median of 5, CPython 3.13.18, this VM):
  kit examples 109.5 ms total; practice test 109.5 ms (cap 1.6 s);
  1.11× the plain textbook baseline over the kit examples plus the
  generated hidden shapes (1,098 ms vs 1,215 ms).

## Files

- `main.py` — the solver (Python 3.13 stdlib only, deterministic, no network)
- `README.md` — this file
- `LICENSE` — MIT
- `owner.json`, `.makefun/owner.json` — claim file (public wallet)

---

Built for the [Shortest Path Blitz: Fastest Solver Wins](https://make.fun/bounty/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6) bounty on make.fun. Referral: `515temp1`
