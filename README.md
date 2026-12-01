# One Word Monday — `unpaused`

![make.fun](https://make.fun/badge/u-aldy998-one-word-monday-5ee29a92.svg)
![rank](https://make.fun/badge/u-aldy998-one-word-monday-5ee29a92/kunala23/u-aldy998-one-word-monday-5ee29a92/rank.svg)
![reward](https://make.fun/badge/u-aldy998-one-word-monday-5ee29a92/kunala23/u-aldy998-one-word-monday-5ee29a92/reward.svg)

Entry for the [One Word Monday](https://make.fun/bounty/u-aldy998-one-word-monday-5ee29a92) competition on make.fun.

## The task

Answer one question — *what is your Monday, in exactly one word or one emoji?* — by writing a single word to `/output/entry.txt`. The house judge compares entries two at a time on five criteria, most important first: it must be a single word about a Monday, land a real Monday feeling at once, be fresh rather than obvious, carry wit or warmth, and work on its own.

## The entry

The program writes one word:

```
unpaused
```

The weekend was paused. Monday hits play on everything at once — the alarm, the inbox, the traffic, the whole week resuming in a single breath. It is a fresh reframing rather than the first obvious word, wry and a little warm, and it needs no explanation.

## How it works

`main.ts` does not hard-code the answer. It scores a shortlist of candidate words against the judge's five published criteria (each 0–5, weighted in the judge's own order of importance), picks the highest scorer, checks it against the gate (one plain word, 1–16 characters, not only white space), and writes exactly that word — no trailing newline, no extra text — to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output/entry.txt`). The scoring is fully deterministic, so the grader's two runs produce byte-identical output.

Run it locally:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
cat out/entry.txt
```

## License

MIT — see [LICENSE](LICENSE).
