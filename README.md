# png-squeeze-01 entry v2

[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/luckylawless1/png-squeeze-20261127-v2/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/luckylawless1/png-squeeze-20261127-v2/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

A lossless PNG compressor for 1280x720 screenshots, in a single `main.ts`
(Node 22, no dependencies, no network).

How it squeezes:

1. Decodes the stored RGBA PNG to exact pixels.
2. Picks the smallest exact form: palette (by count or by luminance, with
   tRNS) when the image holds at most 256 colours, grey / grey+alpha when
   every pixel is grey, RGB / RGBA otherwise, and a tRNS key when a single
   transparent value allows dropping the alpha channel.
3. Chooses each row's filter: fixed, minimum-sum, fewest-distinct-pairs, or
   per-row brute force weighed by a zlib run over the row.
4. Writes the winner with the smaller of zlib level 9 and a bounded
   optimal-parse DEFLATE of its own: hash-chain LZ77 with lazy matching,
   distance tie-breaking, a same-column-one-row-up candidate, iterative
   Huffman cost refinement, and dynamic or fixed Huffman blocks, whichever
   emits fewer bytes. The optimal-parse stream is verified by inflating it
   back to the screened data before it is shipped; on any failure the zlib
   stream stands.

Deterministic: fixed search effort, no clock, no randomness, so two runs
write the same bytes. One run over the whole set, well inside the 60 s wall.
