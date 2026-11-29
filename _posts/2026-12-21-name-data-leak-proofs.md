---
layout: post
title: "How to prove your name-matching training data does not leak into your test set"
description: "Exact-match deduplication is not enough for names. Here is a multi-key check you can run before every training run."
date: 2026-12-21 09:00:00 +0530
author: Vaibhav D A
---

Say you train a model to decide whether *Mohammed Al Rashid* and *Muhammad Alrashid* are the same person. Where do the training pairs come from? Almost every public source of name pairs is built from the same few places: Wikidata, government sanctions lists and company registries. So your training pairs and somebody's test pairs probably overlap, even if nobody meant them to.

We learned this the hard way. A strict check showed that part of our training data overlapped a public test set. An earlier result had looked better than it really was. Since then, every training run must first produce a proof of zero overlap.

**The one thing to take away:** for names, "deduplicated" means nothing until you say *under which normalisation*. Use several, and make the check block the training run.

## Why exact matching misses most leaks

The simple check hashes each `(name_a, name_b)` pair and intersects the two sets. It catches copy-paste duplicates. It misses all of these, which are the same pair as far as a model is concerned:

| Train | Test | Caught by |
|---|---|---|
| `Vladimir PUTIN` | `vladimir putin` | casefold |
| `O'Brien, Patrick` | `Patrick OBrien` | sorted |
| `Putin Vladimir` | `Vladimir Putin` | sorted |
| `Владимир Путин` | `Vladimir Putin` | translit |
| `Acme Holdings Ltd.` | `ACME HOLDINGS LIMITED` | core |

A model learns the *identity*, not the bytes. If the identity is in training, the test row is not really held out.

## Normalise several ways, compare every way

Compute several keys per name. Each key folds away a different kind of variation:

```python
import re, unicodedata
from icu import Transliterator  # PyICU

_TR = Transliterator.createInstance("Any-Latin; Latin-ASCII")
LEGAL = {"ltd", "limited", "llc", "inc", "incorporated", "plc", "gmbh",
         "sa", "pvt", "private", "co", "company", "corp", "corporation"}

def _tokens(s: str) -> list[str]:
    # drop punctuation first, so "O'Brien" becomes "obrien", not "o brien"
    return re.sub(r"[^\w\s]", "", s.casefold()).split()

def keys(name: str) -> dict[str, str]:
    nfkc = unicodedata.normalize("NFKC", name).strip()
    toks = _tokens(nfkc)
    latin = _tokens(_TR.transliterate(nfkc))
    return {
        "exact":    nfkc,
        "casefold": nfkc.casefold(),
        "nopunct":  " ".join(toks),
        "sorted":   " ".join(sorted(toks)),
        "translit": " ".join(sorted(latin)),
        "core":     " ".join(sorted(t for t in latin if t not in LEGAL)),
    }
```

Key a pair by its two names, in either order, under each scheme:

```python
def pair_keys(a: str, b: str) -> set[tuple[str, str, str]]:
    ka, kb = keys(a), keys(b)
    return {(scheme, *sorted((ka[scheme], kb[scheme]))) for scheme in ka}
```

Build the key index for every protected test set. Then stream the training file through it:

```python
def prove_no_overlap(train_pairs, protected: dict[str, list[tuple[str, str]]]):
    index = {}
    for set_name, pairs in protected.items():
        for a, b in pairs:
            for k in pair_keys(a, b):
                index.setdefault(k, set()).add(set_name)
    hits = {}
    for i, (a, b) in enumerate(train_pairs):
        for k in pair_keys(a, b):
            for set_name in index.get(k, ()):
                hits.setdefault((set_name, k[0]), []).append(i)
    return hits  # must be empty, or the run refuses to start
```

**Worked example.** Take the training pair (`Putin Vladimir`, `V. Putin`) and the test pair (`vladimir putin`, `V Putin`). Under `exact` and `casefold` they differ. Under `sorted` both become (`putin v`, `putin vladimir`). The proof reports one hit, in the `sorted` scheme, and the run stops.

Two practical notes:

- **Check single names too, not just pairs.** If a test *person* appears in training paired with a different alias, the model has still seen that identity. Key each training name against the test sets' names, and drop any training row that touches one.
- **Report counts, never names.** The proof prints a table of counts per test set and per key. That table can go into logs and reviews without exposing anyone's personal data.

## Keeping a sealed set out of training without opening it

Keep one test set sealed: encrypted, and opened only by an explicit decision. You still need to keep it out of training without reading it. So the sealed set ships with a list of **salted hashes of its keys**. The proof hashes the training keys with the same salt and checks membership. Rows that collide are dropped. Nobody reads the sealed names.

## Make the proof a gate, not a report

A report is easy to skip at 2 a.m. So the training launcher runs the proof first and exits with an error if any count is above zero. The proof's output (counts per set and per key, plus hashes of the input files) is saved next to the model. Anyone can later check which data a model saw.

A second rule goes with it: **every look at a test set is logged, and a second look at the same model is refused.** That stops quiet tuning against a test set, the other common way benchmark numbers get inflated.

## What it caught

On our own data, the first full run removed a large slice of training rows. Almost all of them matched only under the looser keys: `sorted`, `translit` and `core`. The exact-hash check we had trusted before would have passed every one.

If you are about to publish "we beat X on benchmark Y" for name matching, run this first. The overlap is easier to create than you think.
