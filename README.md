# png-squeeze — lossless screenshot recompressor

[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/slarkand/png-squeeze-20261127/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/slarkand/png-squeeze-20261127/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

One program (`main.ts`, Node 22, built-ins only) that losslessly recompresses
1280×720 RGBA screenshots into the smallest PNG it can.

How it squeezes:

- **Colour-type reduction** — a palette (type 3) when the image holds at most
  256 colours, grey (type 0) or grey+alpha (type 4) when every pixel is grey,
  RGB (type 2) when opaque, RGBA (type 6) otherwise; a single fully
  transparent value is keyed by tRNS instead of an alpha channel.
- **Per-row filter search** — every row is tried under fixed filters, the
  minimum-sum and fewest-pairs heuristics, and brute force (each of the five
  filters weighed by a short zlib run over the bytes before it); the winner is
  weighed by a real zlib run, not a guess.
- **Strongest deflate** — the winning form is re-compressed at zlib level 9
  with maximum window memory.

The work is a fixed set of choices, so the output is deterministic (two runs
write identical bytes) and the 60-second wall is budgeted by work, never by
the clock.
