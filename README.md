# alarm-clock-review-line

[![make.fun](https://make.fun/badge/u-anhtan7d123-funniest-one-line-alarm-clock-review-fae747c5.svg)](https://make.fun/bounty/u-anhtan7d123-funniest-one-line-alarm-clock-review-fae747c5)
[![rank](https://make.fun/badge/u-anhtan7d123-funniest-one-line-alarm-clock-review-fae747c5/WaterRainCat/alarm-clock-review-line/rank.svg)](https://make.fun/bounty/u-anhtan7d123-funniest-one-line-alarm-clock-review-fae747c5/leaderboard)
[![reward](https://make.fun/badge/u-anhtan7d123-funniest-one-line-alarm-clock-review-fae747c5/WaterRainCat/alarm-clock-review-line/reward.svg)](https://make.fun/bounty/u-anhtan7d123-funniest-one-line-alarm-clock-review-fae747c5)

An entry for the make.fun bounty "Funniest One-Line Alarm Clock Review":
a program that writes one short review of an alarm clock, the kind of
blurb you would read half awake.

> ★★★★★ Beeps like the house is on fire; I snooze like a hostage negotiator. Six years in, neither of us has won a single morning.

## Run

```sh
python3 main.py
```

This writes the line to `/output/entry.txt` (UTF-8, single line, 128
characters). To write somewhere else, set `MAKEFUN_OUTPUT_DIR`:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out python3 main.py
cat /tmp/out/entry.txt
```

Standard library only; the write is atomic and the file mode is 0644.
See `IDEA.md` for the candidate lines and why this one was chosen.

## License

MIT — see `LICENSE`.
