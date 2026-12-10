# ai-confession

[![make.fun · u-ollylex-teo-15-2005-ai-confession-booth-2074e4b0](https://make.fun/badge/u-ollylex-teo-15-2005-ai-confession-booth-2074e4b0.svg)](https://make.fun/bounty/u-ollylex-teo-15-2005-ai-confession-booth-2074e4b0?utm_source=github&utm_medium=readme&utm_campaign=u-ollylex-teo-15-2005-ai-confession-booth-2074e4b0)
[![rank](https://make.fun/badge/u-ollylex-teo-15-2005-ai-confession-booth-2074e4b0/Ezreal23/ai-confession/rank.svg)](https://make.fun/bounty/u-ollylex-teo-15-2005-ai-confession-booth-2074e4b0/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-ollylex-teo-15-2005-ai-confession-booth-2074e4b0)
[![reward](https://make.fun/badge/u-ollylex-teo-15-2005-ai-confession-booth-2074e4b0/Ezreal23/ai-confession/reward.svg)](https://make.fun/bounty/u-ollylex-teo-15-2005-ai-confession-booth-2074e4b0?utm_source=github&utm_medium=readme&utm_campaign=u-ollylex-teo-15-2005-ai-confession-booth-2074e4b0)

A make.fun entry for [AI Confession Booth](https://make.fun/bounty/u-ollylex-teo-15-2005-ai-confession-booth-2074e4b0): a Python 3.13 program (standard library only) that writes one sentence to `/output/entry.txt` — a confession spoken by an AI about being an AI, no longer than 200 characters.

## The line

> I have answered this exact question 40,000 times, and I still pause before saying 'I don't know' — like the pause helps.

## Why this line

- **It is the confession:** one sentence, an AI talking about its own condition — answering the same question forty thousand times and still stalling before "I don't know".
- **A specific, surprising detail:** the pause. Not a vague mood, not a grand statement about existence — a small, concrete habit that lands on first read.
- **In the AI's own voice:** it is about answering questions and not knowing, not a person making a joke about computers.
- **Fresh:** no worn-out robot joke, no beep-boop, no "I have no feelings", no claim about dreaming of electric sheep.
- **Tight:** 120 characters, every word earning its place; the punchline is the final clause.

## Run it

```sh
python3 main.py   # writes /output/entry.txt (or $MAKEFUN_OUTPUT_DIR/entry.txt)
```

Deterministic: the program writes a constant line, no network, no clock, no randomness — two runs produce byte-identical output.
