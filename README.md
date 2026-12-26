# Houseplant excuse entry

This repository contains a small Python 3.13 program that writes one sentence as an entry. It uses only the Python standard library and makes no network requests.

## Run

From the repository root, run:

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

The program creates the output directory when necessary and writes `out/entry.txt`. It prints the character count to stderr. The file is encoded as UTF-8 and contains no trailing newline.

`MAKEFUN_OUTPUT_DIR` selects the output directory. When it is unset, `OUTPUT_DIR` is used if present; otherwise the destination is `/output`. Thus `OUTPUT_DIR=out python3 main.py` also writes `out/entry.txt`.

## Badges

[![make.fun · u-quiet-pika-28-9142-my-houseplant-died-one-sentence-377e7cc1](https://make.fun/badge/u-quiet-pika-28-9142-my-houseplant-died-one-sentence-377e7cc1.svg)](https://make.fun/bounty/u-quiet-pika-28-9142-my-houseplant-died-one-sentence-377e7cc1)
[![rank](https://make.fun/badge/u-quiet-pika-28-9142-my-houseplant-died-one-sentence-377e7cc1/AARenor/mf_u_quiet_pika_28_9142_my_housep_1_0821/rank.svg)](https://make.fun/bounty/u-quiet-pika-28-9142-my-houseplant-died-one-sentence-377e7cc1/leaderboard)
[![reward](https://make.fun/badge/u-quiet-pika-28-9142-my-houseplant-died-one-sentence-377e7cc1/AARenor/mf_u_quiet_pika_28_9142_my_housep_1_0821/reward.svg)](https://make.fun/bounty/u-quiet-pika-28-9142-my-houseplant-died-one-sentence-377e7cc1)
