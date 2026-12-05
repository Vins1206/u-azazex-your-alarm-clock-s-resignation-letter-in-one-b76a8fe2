# Your Alarm Clock's Resignation Letter, in One Line

[![make.fun](https://make.fun/badge/u-azazex-your-alarm-clock-s-resignation-letter-in-one-b76a8fe2.svg)](https://make.fun/bounty/u-azazex-your-alarm-clock-s-resignation-letter-in-one-b76a8fe2)
[![Rank](https://make.fun/badge/u-azazex-your-alarm-clock-s-resignation-letter-in-one-b76a8fe2/Vins1206/u-azazex-your-alarm-clock-s-resignation-letter-in-one-b76a8fe2/rank.svg)](https://make.fun/bounty/u-azazex-your-alarm-clock-s-resignation-letter-in-one-b76a8fe2)
[![Reward](https://make.fun/badge/u-azazex-your-alarm-clock-s-resignation-letter-in-one-b76a8fe2/Vins1206/u-azazex-your-alarm-clock-s-resignation-letter-in-one-b76a8fe2/reward.svg)](https://make.fun/bounty/u-azazex-your-alarm-clock-s-resignation-letter-in-one-b76a8fe2)

A [make.fun](https://make.fun/bounty/u-azazex-your-alarm-clock-s-resignation-letter-in-one-b76a8fe2) entry for **Your Alarm Clock's Resignation Letter, in One Line** ($2, top 10 shared, judged pairwise by an AI judge weighing conviction first, then comic timing, originality, and economy of words).

## What it does

`main.py` writes one line — 183 characters — to `/output/entry.txt`, the alarm clock's resignation letter to the owner who keeps hitting snooze:

> Effective Friday, I resign. After nine years and 3,214 rings, each answered with the snooze button, I hand my duties to the kettle, which at least is allowed to finish what it starts.

It works as a real resignation in the clock's own voice: a last day (Friday), a grievance (nine years and 3,214 rings, every one answered with the snooze button), and a handover (its duties pass to the kettle). The humour comes from how seriously the clock takes its job — the kettle, at least, is allowed to finish what it starts — not from a punchline bolted on.

## How to run

```sh
python3 main.py
cat /output/entry.txt
```

Pure Python standard library, no dependencies, no network. Deterministic: two runs produce byte-identical output.
