---
layout: post
title: "The IBAN that was one character short"
description: "How a silent off-by-one in an invoice template became our first merged open-source PR (invoice-x/invoice2data #806)"
date: 2026-12-05 09:00:00 +0530
author: Vaibhav D A
---

## The problem

invoice2data is a Python library that pulls fields such as dates, totals and bank details out of PDF invoices, using one YAML template per supplier. Accounting tools, Odoo among them, sit downstream and trust what it returns.

In September, the maintainer, bosd, opened issue #758 about a report from a user. An Austrian IBAN, `AT97 2011 1845 5353 1300` (20 characters, valid), was being extracted as `AT97201118455353130` (19 characters, invalid). Odoo rejected the IBAN, and the invoice import silently lost its payment details.

The cause was a regex pattern copied between templates. It read the body of the IBAN as repeats of 3–5 characters, and for some country lengths those repeats stopped one character short. Nothing in invoice2data noticed. As far as the library knew, the field was "present", so the bug only showed up when a downstream system checked the IBAN.

The issue asked for two things: a `type: iban` that checks the value at extraction time, and an audit of the brittle patterns in the bundled templates.

## What we found

While reading the template the issue pointed to, `nl.anwb.yml`, we found a second problem. Its IBAN pattern had three capturing groups. invoice2data's regex parser rejects patterns with more than one group, so that field had never extracted anything, at any length. Nobody had seen this because the template had no test fixture.

So there were two bugs in the same place: the field didn't work at all, and the pattern behind it cut some IBANs short.

## What we changed

- **A new field type, `type: iban`,** next to `int`, `float` and `date`. It removes spaces and hyphens and upper-cases the value. It then checks the length and the ISO 13616 mod-97 checksum, using the validator the project already had. A value that fails is dropped and a warning is logged. The aim was simple: a wrong IBAN should never reach the output.
- **The regex parser removes dropped values,** so a valid IBAN still comes through when an invalid match sits next to it.
- **`nl.anwb.yml` uses the new type,** with a pattern that reads 4-character blocks plus an optional short tail. The Austrian example now extracts in full.
- **13 new tests** cover spaces, hyphens, lower case, a bad checksum, the exact one-short case from the issue, mixed valid and invalid matches, and the ANWB template on compact, spaced, hyphenated, CRLF and Austrian inputs. Every IBAN in the tests is a public example number.

We also wrote down what we did not do. We did not migrate the other ~20 templates, because each needs its own fixture check and is better done one at a time. And we noted one known limit of the new pattern, along with why it is safe: in that case the over-long value fails the checksum and is dropped. A value is never output wrong.

## How it got merged

The full test suite passed apart from one test that needs ImageMagick, which we flagged as unrelated. pre-commit, mypy and ty passed, and coverage went up slightly. bosd approved with "Thanks, LGTM." The PR was opened on 1 December and merged on 3 December.

## What we took from it

- **Validate at the boundary.** The real bug was not the regex. It was that nothing checked the IBAN until someone downstream rejected it. A checksum at extraction time turns a silent wrong value into a logged, dropped one.
- **Read the code around the bug, not only the line in the issue.** The second bug, a field that never extracted, sat in the same file and was invisible without a fixture.
- **Say what you did not do.** A short "Not in this PR" section makes a change easy to say yes to.

Link: https://github.com/invoice-x/invoice2data/pull/806
