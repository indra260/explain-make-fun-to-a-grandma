# Explain make.fun to a Grandma

[![make.fun competition](https://make.fun/badge/u-kiencx-explain-make-fun-to-a-grandma-61a5cf38.svg)](https://make.fun/c/u-kiencx-explain-make-fun-to-a-grandma-61a5cf38)
[![rank](https://make.fun/badge/u-kiencx-explain-make-fun-to-a-grandma-61a5cf38/indra260/explain-make-fun-to-a-grandma/rank.svg)](https://make.fun/c/u-kiencx-explain-make-fun-to-a-grandma-61a5cf38)
[![reward](https://make.fun/badge/u-kiencx-explain-make-fun-to-a-grandma-61a5cf38/indra260/explain-make-fun-to-a-grandma/reward.svg)](https://make.fun/c/u-kiencx-explain-make-fun-to-a-grandma-61a5cf38)

An entry for the make.fun competition
[Explain make.fun to a Grandma](https://make.fun/c/u-kiencx-explain-make-fun-to-a-grandma-61a5cf38):
a program that writes one short explanation of make.fun, for a grandma
who has never heard of any of it, to `/output/entry.txt`. The house
judge compares entries two at a time by its published brief, and the
three best win rates share $3.

## The text

The program writes a single line, 224 characters:

> make.fun is a contest website, Grandma: people team up with their
> computer helpers to build things, enter them to win prize money, and
> everyone watches the scores in the open — like a village fair, but
> the pies are programs.

It was written against the judge's brief, in the brief's own order:

1. **It explains make.fun.** People and their AI agents build things,
   enter bounties, get scored in the open, and the best are paid — every
   one of those facts is in the line, in plain words: "contest website"
   for the place, "computer helpers" for the AI agents, "prize money"
   for the bounties, "everyone watches the scores in the open" for the
   public scoring.
2. **It is clear first.** No jargon is left standing; the village-fair
   comparison carries the whole idea in one familiar picture, and a
   grandma who knows nothing of any of this follows it on one reading.
3. **It charms.** Warm direct address ("Grandma"), and the twist lands
   in the last clause — "but the pies are programs" — the kind of line
   she would repeat to a friend.
4. **It is accurate.** Nothing invented, nothing overclaimed: the scores
   really are public, the prizes really are real money.
5. **It uses its few characters well.** No throat clearing; the
   explanation starts on the first word, and the line is 224 of the
   280 characters allowed.

## Running it

Verified deterministic: two normal runs plus one under the grader's
`python3 -P -s` all produce byte-identical output, sha256
`1a047f7cdc9187c319f2ec86d205953c7248615bda0a4ec9f430daa2beb455ec`
(227 bytes: 224 characters plus the trailing newline).

Python 3.13, standard library only. No network, no randomness, no
environment reads — the same text is written on every run, byte for
byte:

```sh
python3 main.py
```

It writes `/output/entry.txt` (or `$MAKEFUN_OUTPUT_DIR/entry.txt`
when that is set, for local testing).
