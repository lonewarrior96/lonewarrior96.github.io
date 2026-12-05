---
layout: post
title: "Why \"sāī\" became \"सी\": a one-flag bug in a Sanskrit transliterator"
description: "A 3-line fix in vidyut-lipi (ambuda-org/vidyut #276), and the testing that made a 3-line fix easy to merge"
date: 2026-12-05 09:10:00 +0530
author: Vaibhav D A
---

## The problem

vidyut is a Rust toolkit for Sanskrit and Indic text from the Ambuda project. Its `lipi` crate transliterates between scripts: romanised schemes such as IAST, ISO 15919, Harvard-Kyoto and SLP1, and Indic scripts such as Devanagari and Telugu.

Issue #253 showed that when a long ā was followed by another vowel, the ā disappeared on the way into Devanagari:

| Input (IAST) | Output | Expected |
| --- | --- | --- |
| `sāī` | सी | साई |
| `sāu` | सु | साउ |
| `bhāī` | भी | भाई |

Devanagari to IAST worked, so text did not survive a round trip. For anyone typing Hindi or Sanskrit in romanised form, ordinary words like भाई (brother) came out wrong.

## What we found

Indic scripts are abugidas. A consonant carries an inherent vowel, other vowels attach to it as marks (ा, ी, ु), and a vowel with no consonant before it is written as an independent letter (ई, उ).

The transliterator handles this with a flag. When it writes a consonant, it pushes a virama, the sign that removes the inherent vowel, and sets `had_virama = true`. When a vowel comes next, it pops the virama and writes the vowel mark instead.

The bug: after the vowel mark replaced the virama, the flag stayed `true`. So when a second vowel arrived, the code thought it was still right after a bare consonant. It popped the last thing in the output, which was the ā mark itself, and wrote ī as a mark in its place. That is how `sāī` became सी.

The same stale flag explained cases the issue did not list. If an anusvara, visarga or avagraha came after the mark (`kāṃa`, `kāḥa`, `kā'i`), the second vowel popped that sign instead. And the short-a path already cleared the flag, which is why `saī` worked while `sāī` did not.

## What we changed

The fix is 3 lines: clear `had_virama` once a vowel mark has replaced the virama, because the mark completes the syllable.

Most of the work was showing that those 3 lines were safe:

- **A new test,** `sanskrit_vowel_after_dependent_vowel`, checks every row from the issue both ways across Devanagari, IAST, Harvard-Kyoto, SLP1, Telugu and ISO 15919, plus the anusvara, visarga and avagraha cases. It fails on `main` and passes with the fix.
- **The full workspace passes:** `cargo test --workspace` gives 3,428 passed and 0 failed. The Python bindings tests pass too (258), and so do fmt and clippy.
- **A differential check.** We ran `main` and the fixed branch on many romanised inputs into every scheme, plus 20,000 random IAST and SLP1 strings each into 14 abugidas. Every difference was a case where `main` dropped text and the fix kept it. No input that round-tripped before stopped round-tripping, and outputs from abugidas, and between alphabets, did not change at all.

We also named a related case we deliberately left alone: the flag also stays set after a consonant followed by a non-vowel. Changing that could touch nukta and separator handling, so it belongs in its own issue.

## How it got merged

The PR was opened on 4 December and merged by tbdasap the same day, about 13 hours later, with no change requests. The PR says plainly that we used an AI coding assistant to trace the bug and draft the change, and that we checked the failing and passing runs and reviewed the diff ourselves.

## What we took from it

- **A small diff needs big evidence.** Three changed lines in a transliterator's core loop could break anything. The differential run over 40,000 random strings is what turns "we think it's fine" into "here is what changed, and all of it is better."
- **Find the cause, not the symptom.** Special-casing `āī` would have fixed the issue's table and missed `kāṃa` and `kā'i`. The stale flag explained all of them at once.
- **Be open about tools.** Saying how the work was done costs nothing and builds trust with maintainers.

Link: https://github.com/ambuda-org/vidyut/pull/276
