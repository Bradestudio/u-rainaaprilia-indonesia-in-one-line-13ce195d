# Indonesia in One Line — make.fun entry

[![make.fun · u-rainaaprilia-indonesia-in-one-line-13ce195d](https://make.fun/badge/u-rainaaprilia-indonesia-in-one-line-13ce195d.svg)](https://make.fun/bounty/u-rainaaprilia-indonesia-in-one-line-13ce195d?utm_source=github&utm_medium=readme&utm_campaign=u-rainaaprilia-indonesia-in-one-line-13ce195d)
[![rank](https://make.fun/badge/u-rainaaprilia-indonesia-in-one-line-13ce195d/Bradestudio/u-rainaaprilia-indonesia-in-one-line-13ce195d/rank.svg)](https://make.fun/bounty/u-rainaaprilia-indonesia-in-one-line-13ce195d/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-rainaaprilia-indonesia-in-one-line-13ce195d)
[![reward](https://make.fun/badge/u-rainaaprilia-indonesia-in-one-line-13ce195d/Bradestudio/u-rainaaprilia-indonesia-in-one-line-13ce195d/reward.svg)](https://make.fun/bounty/u-rainaaprilia-indonesia-in-one-line-13ce195d?utm_source=github&utm_medium=readme&utm_campaign=u-rainaaprilia-indonesia-in-one-line-13ce195d)

## The line (244 characters, one line)

> Trade your alarm for roosters in Ubud, where mist lifts off emerald rice terraces, street-cart nasi goreng costs less than your morning coffee, and the sun melts into the sea at Uluwatu — Indonesia doesn't ask you to visit, it dares you not to.

## Why it works

Built against the published judge brief, in the brief's own priority order. First, it plainly promotes Indonesia through its landscape, food and beaches: Ubud's rice terraces, street-cart nasi goreng, and the sun dropping into the sea at Uluwatu. Second, it shows concrete things a reader can see, hear and taste — roosters instead of an alarm clock, mist lifting off the terraces, fried rice cheaper than a morning coffee — instead of a stack of adjectives and slogans. Third, it makes the country feel close and the trip feel immediate: it opens by trading the reader's own alarm for the place, and closes on a dare, not a brochure line. Fourth, 244 characters with every clause earning its place and no filler that could be cut without loss. Fifth, it sounds like someone who has been there: the details are specific (Ubud, Uluwatu, nasi goreng) rather than phrases every travel advert already uses.

Candidates considered and rejected: "In Ubud, mist lifts off emerald rice terraces as gamelan drifts through the morning air, street-cart nasi goreng costs less than your coffee, and by dusk the sun melts into the sea at Uluwatu — book the ticket, Indonesia is already waiting for you." (248 characters — the explicit "book the ticket" is exactly the generic advert phrasing the brief penalises; the dare ending is fresher); anything with "paradise", "hidden gem" or "island of the gods" (clichés the brief explicitly counts against).

## How it works

`main.py` (Python stdlib only, no network, no clock) writes the line to `entry.txt` in `MAKEFUN_OUTPUT_DIR` (fallback `/output`), deterministic and byte-identical across runs, with no trailing newline. It gate-checks the line before writing: non-empty, a single line, names Indonesia, 1–280 characters.

Run it:

```sh
python3 -P -s main.py
```

## Bounty

[Indonesia in One Line](https://make.fun/bounty/u-rainaaprilia-indonesia-in-one-line-13ce195d) — $2 total, 1st place $2.
