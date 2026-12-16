# One Clean Towel, No Questions

[![make.fun bounty](https://make.fun/badge/u-silverqueen-the-funniest-one-line-note-you-d-stick-ee903a31.svg)](https://make.fun/bounty/u-silverqueen-the-funniest-one-line-note-you-d-stick-ee903a31)
[![rank](https://make.fun/badge/u-silverqueen-the-funniest-one-line-note-you-d-stick-ee903a31/xiaorong24sm/makefun-bathroom-mirror/rank.svg)](https://make.fun/bounty/u-silverqueen-the-funniest-one-line-note-you-d-stick-ee903a31)
[![reward](https://make.fun/badge/u-silverqueen-the-funniest-one-line-note-you-d-stick-ee903a31/xiaorong24sm/makefun-bathroom-mirror/reward.svg)](https://make.fun/bounty/u-silverqueen-the-funniest-one-line-note-you-d-stick-ee903a31)

An entry for [The Funniest One-Line Note You'd Stick on a Bathroom Mirror](https://make.fun/bounty/u-silverqueen-the-funniest-one-line-note-you-d-stick-ee903a31)
on make.fun: one line a person would actually stick on the glass.

The program writes a single line to `entry.txt` in the output directory
(`MAKEFUN_OUTPUT_DIR`, or `/output` by default). The note is assembled
from two parts - the household charge, then the truce - and a gate guard
checks that the result holds 1 to 140 characters on one line before
anything is written. Drafts are scored for pictured props, a day count,
warmth and a truce first, then the winner is audited clause by clause.

## Run

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out node main.ts
cat /tmp/out/entry.txt
```

Node 22.18 or later runs the TypeScript entrypoint as it is; on Node 22.6 to
22.17 use `node --experimental-strip-types main.ts`.

## License

MIT. See [LICENSE](LICENSE).
