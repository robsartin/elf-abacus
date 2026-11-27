# 0022. Iterate crossover with fresh seeds, not with its own output

Status: Accepted (2026-11-27)

Builds on ADR 0020 (crossover) and ADRs 0018 and 0019 (window superoptimiser); neither is edited.

## Context
The pipeline is best-of, then crossover, then the superoptimiser. After the 2026-11-26 round the
open questions were whether the stages pay off when repeated, whether the crossover search
constants (`BASES`, `REFINED`, `REFINE_BUDGET`, `ORDER_TRIES` in `src/elf_abacus/crossover.py`)
were set too low, and whether the superoptimiser should run before crossover.

Measured on 2026-11-27 on the 100 puzzles with the longest programs in the then-best file (33,091
instructions on that sample), crossing over all 33 candidate files, 4 workers. Seeds are the
`--seed` values of `elf_abacus.crossover`; the scratch harness that produced the numbers is not
committed.

## Decision
- Crossover takes `--seed` (and `--bases`, `--refined`, `--refine-budget`, `--order-tries`). The
  default seed 0 reproduces the order search every earlier run already did; the defaults of all
  other settings are unchanged.
- To squeeze the candidate pool again, run crossover with a seed not used before and keep the best
  of the outputs. Seed 0 on the unchanged pool gained 24 on the sample (it replays old orders);
  seeds 1, 2, 3 and 4 gained 120 to 128 each (sample totals 32,971, 32,967, 32,963 and 32,968, a
  spread of about 3). The best of 2, 3 and 4 seeds reached about 32,950, 32,939 and 32,930.
- A larger `--order-tries` is the cheapest way to buy more of that: 160 tries (seed 3) reached
  32,932 for 2.3 times the CPU, between the best of two default seeds (about 32,950, 2.0 times)
  and of three (about 32,939, 3.0 times).
- Run the window superoptimiser last. On the best-of the fresh-seed outputs it still took 7 off
  (32,915 to 32,908) in two minutes.

## Result
- **Second pass on its own output**: crossing over all files plus a previous crossover output and
  its superoptimised version, with the same seed, gained 1 (33,065 to 33,064). With a fresh seed it
  gave exactly the best of the independent fresh-seed runs (32,940), so feeding output back adds no
  derivation that independent seeds do not find.
- **Larger `BASES`/`REFINED`/`REFINE_BUDGET`**: `BASES=12, REFINED=4` gave 32,963 for +23% CPU and
  `REFINE_BUDGET=40` gave 32,964 for +19% CPU, both inside the 3-point seed spread of the default
  (32,967 on average).
- **Superoptimiser before crossover**: superoptimising the eight shortest candidates of every
  puzzle (window 5) and adding them to the pool gave 32,968, identical to crossover without them
  at the same seed. Superoptimised programs alone, with no crossover, reached 32,986, which beats
  best-of but not crossover; adding them to four crossover seeds changed the best-of by 1.

## Alternatives rejected
- **Feed crossover its own output and the superoptimised output back as candidates**: no gain over
  independent fresh seeds at equal cost (above), and a same-seed second pass finds nothing.
- **Raise `BASES`, `REFINED` or `REFINE_BUDGET` by default**: the gain is below the seed spread, so
  the extra CPU buys nothing measurable.
- **Superoptimise the candidates before crossover**: no gain over superoptimiser-last, and it costs
  a separate pass over many more programs.
- **Raise the `ORDER_TRIES` default now**: it helped at about equal cost, but the margin over seeds
  (about 10 on the sample) comes from one run; it stays a flag until a whole-set run confirms it.

## Consequences
- The sample is the longest 19% of the total, so its gains may overstate the whole-set gain; the
  whole-set effect of a fresh seed is not yet measured.
- Seeds must be remembered: a repeated seed on the same pool repeats the work. The submissions log
  (`docs/submissions.md`) should note the seed of each crossover run from now on.
