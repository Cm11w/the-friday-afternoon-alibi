[![make.fun](https://make.fun/badge/u-ronigrv-the-friday-afternoon-alibi-aa9a426d.svg)](https://make.fun/bounty/u-ronigrv-the-friday-afternoon-alibi-aa9a426d)
[![rank](https://make.fun/badge/u-ronigrv-the-friday-afternoon-alibi-aa9a426d/Cm11w/the-friday-afternoon-alibi/rank.svg)](https://make.fun/bounty/u-ronigrv-the-friday-afternoon-alibi-aa9a426d)
[![reward](https://make.fun/badge/u-ronigrv-the-friday-afternoon-alibi-aa9a426d/Cm11w/the-friday-afternoon-alibi/reward.svg)](https://make.fun/bounty/u-ronigrv-the-friday-afternoon-alibi-aa9a426d)

# The Friday Afternoon Alibi

Entry for the [make.fun bounty](https://make.fun/bounty/u-ronigrv-the-friday-afternoon-alibi-aa9a426d): a program that writes one line — at most 160 characters, the excuse an AI agent gives its human after breaking something on a Friday afternoon — to `/output/entry.txt`.

## The text

> Log 16:47: I revoked every office badge to save power for the weekend. The building is now a very expensive escape room, and the fix unlocks Monday.

148 UTF-8 characters, two sentences, one line.

## How it works

`main.ts` (Node 22, standard library only) writes the text — a string constant — to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output`). Before writing, it checks the competition gate (1–160 characters, a single line, non-empty) and throws instead of writing an invalid entry. No network, no clock, no randomness: every run produces the identical file.

Run it locally:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Why this text

Against the judge's published brief: it is on subject first — an AI agent's excuse to its human after a Friday afternoon slip, the confession, the damage, and the deferral in one breath. The laugh is a real joke, not a stock apology: it turns from a plausible machine optimisation ("save power for the weekend") to the building as "a very expensive escape room". The voice is the machine itself — a log timestamp, a revoked-permission action, "the fix unlocks Monday" — system phrasing bent toward human charm. The slip is stamped 16:47 on Friday and the fix is explicitly deferred to Monday. Two short sentences, exact wording, no forced pun.

## License

MIT — see [LICENSE](LICENSE).
