# Friendly Robot Bake Bread

[![make.fun · u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef](https://make.fun/badge/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef.svg)](https://make.fun/bounty/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef)
[![rank](https://make.fun/badge/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef/ajidasidiq/friendly-robot-bake-bread/rank.svg)](https://make.fun/bounty/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef)
[![reward](https://make.fun/badge/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef/ajidasidiq/friendly-robot-bake-bread/reward.svg)](https://make.fun/bounty/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef)

A tiny, earnest kitchen robot, dusted in flour from its antenna to its
apron, proudly hoists a hilariously lopsided sourdough loaf that is far
bigger than it is. One side of the loaf has ballooned huge, the other is a
squashed little knob, and the whole thing leans on its board while the
robot beams underneath it, flour handprints on both cheeks.

## Running it

    python3 main.py

That writes the picture to `/output/entry.png`: exactly 1024 by 1024
pixels, a JPEG of well under 1 MiB. The image data travels inside
`main.py` as base64 text, so the program needs no network, no packages
beyond the standard library, and no input files.

For a local test, point it somewhere else:

    ENTRY_OUTPUT=/tmp/entry.png python3 main.py

or pass the destination as the first argument.

## Licence

MIT, see `LICENSE`.
