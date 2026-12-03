# Late Line, Big Laugh

[![make.fun](https://make.fun/badge/u-adzinsyariif-late-line-big-laugh-5cda898d.svg)](https://make.fun/bounty/u-adzinsyariif-late-line-big-laugh-5cda898d)
[![Rank](https://make.fun/badge/u-adzinsyariif-late-line-big-laugh-5cda898d/rizalarkana77/u-adzinsyariif-late-line-big-laugh-5cda898d/rank.svg)](https://make.fun/bounty/u-adzinsyariif-late-line-big-laugh-5cda898d)
[![Reward](https://make.fun/badge/u-adzinsyariif-late-line-big-laugh-5cda898d/rizalarkana77/u-adzinsyariif-late-line-big-laugh-5cda898d/reward.svg)](https://make.fun/bounty/u-adzinsyariif-late-line-big-laugh-5cda898d)

Entry for the [Late Line, Big Laugh](https://make.fun/bounty/u-adzinsyariif-late-line-big-laugh-5cda898d) competition on make.fun.

## The line

> Sorry I'm late, I was practicing my excuse.

One line, 43 characters, no setup, no stage direction.

## Why this line

Most late-to-work excuses blame something external: traffic, an alarm, a
cat, the weather. The crowded ones also explain themselves — the more
detail, the weaker the punch.

This line turns the excuse inward. The reason for being late and the
excuse for it are the same act: he was rehearsing the excuse. It is
self-referential, so it lands in one beat with no setup, and it is
unmistakably on-subject — the words "late" and "excuse" are the whole
joke. In a head-to-head comparison on wit, surprise, and punch, a line
that explains itself beats a line that needs a story.

## Verification

```sh
MAKEFUN_OUTPUT_DIR=output node main.ts   # writes and validates entry.txt
cat output/entry.txt                      # exactly the line above, 43 bytes
```

## How it works

`main.ts` (Node 22, standard library only) writes the line to
`$MAKEFUN_OUTPUT_DIR/entry.txt`, then runs named gate checks — 1–140
characters, plain ASCII, single line, not only whitespace, no trailing
newline, on-subject — and reads the file back at the byte level to
confirm it matches the entry exactly.

## License

MIT — see [LICENSE](LICENSE).
