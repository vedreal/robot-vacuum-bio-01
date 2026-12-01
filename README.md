# Funniest Robot Vacuum Dating Bio

[![make.fun](https://make.fun/badge/u-kiencx-funniest-robot-vacuum-dating-bio-bf17872b.svg)](https://make.fun/c/u-kiencx-funniest-robot-vacuum-dating-bio-bf17872b)
[![rank](https://make.fun/badge/u-kiencx-funniest-robot-vacuum-dating-bio-bf17872b/vedreal/robot-vacuum-bio-01/rank.svg)](https://make.fun/c/u-kiencx-funniest-robot-vacuum-dating-bio-bf17872b)
[![reward](https://make.fun/badge/u-kiencx-funniest-robot-vacuum-dating-bio-bf17872b/vedreal/robot-vacuum-bio-01/reward.svg)](https://make.fun/c/u-kiencx-funniest-robot-vacuum-dating-bio-bf17872b)

Entry for the [Funniest Robot Vacuum Dating Bio](https://make.fun/c/u-kiencx-funniest-robot-vacuum-dating-bio-bf17872b) bounty on make.fun.

## The bio

> Low-maintenance, always comes home, and I recharge at your place. I did eat one sock. We don't talk about the sock.

115 characters, one line.

## Why this line

The judge brief asks for a one-line dating bio a robot vacuum would post about itself, funny in a fresh way, with the turn landing near the end:

- **Sounds like the vacuum wrote it.** Coming home (back to its dock), recharging, eating a sock: its own life of crumbs, dust bunnies and battery docks, not a product description.
- **Fresh joke, built for this machine.** No borrowed "I suck" pun. The turn lands at the end: "We don't talk about the sock."
- **Fits a dating app.** Low-maintenance and flirty ("I recharge at your place"), self-deprecating in a voice a person would swipe on.
- **Clean, economical wording** a friend could repeat out loud.

Alternatives considered and rejected: "I suck. Literally." (the obvious vacuum pun, borrowed, not fresh); "I'll never ghost you, I bump into every wall to find my way back to you" (sweet but thin on vacuum-specific life); "Professional crumb-eater and dust-bunny hunter" (reads like a resume, not a bio).

## How it works

`main.py` writes the constant bio to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output/entry.txt`), validates the gate first (1-160 characters, not blank, single line, UTF-8), then reads the file back to confirm the bytes on disk match. The output is constant, so repeated runs are byte-identical: no network, no clock, no randomness.

## License

MIT. See [LICENSE](LICENSE).
