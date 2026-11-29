---
layout: post
title: "Rebuilding table rows from OCR boxes: why one word's height is the wrong ruler"
description: "A short, practical note on parsing scanned bank statements."
date: 2026-12-14 09:00:00 +0530
author: Vaibhav D A
---

A PDF with a text layer gives you table rows almost for free. Words on the same line share a baseline. A scan gives you much less. OCR returns a bag of word boxes, each with `x0, y0, x1, y1` and some text. You have to rebuild the rows yourself.

That step matters more than it looks. If one amount drops out of its row, every check after it fails. The running balance no longer adds up, and a good statement gets flagged as suspicious. Nothing crashes. The output is simply wrong in a way that looks believable.

**The one thing to take away:** when a measurement on one item is noisy, compare it against a steady measurement taken over the whole page, and keep the item's own value as a floor.

## The usual approach: sort and sweep

Sort the boxes by their vertical centre. Walk down the page. Start a new row whenever the next box is "too far" below the current row.

```python
from dataclasses import dataclass

@dataclass
class Box:
    x0: float; y0: float; x1: float; y1: float; text: str
    @property
    def cy(self): return (self.y0 + self.y1) / 2
    @property
    def h(self): return self.y1 - self.y0

def group_rows(boxes, k=0.6):
    rows = []
    for b in sorted(boxes, key=lambda b: b.cy):
        if rows and abs(b.cy - rows[-1]["cy"]) <= k * b.h:
            row = rows[-1]
            row["boxes"].append(b)
            row["cy"] = sum(x.cy for x in row["boxes"]) / len(row["boxes"])
        else:
            rows.append({"cy": b.cy, "boxes": [b]})
    return [sorted(r["boxes"], key=lambda b: b.x0) for r in rows]
```

"Too far" means more than `k` times the box's own height. That is simple and needs no tuning per document. On clean scans it works.

## The bug: short boxes fall out of their row

On real statements, some boxes are much shorter than the line they sit on:

- small `Cr` and `Dr` markers
- amounts clipped by the scan edge, or faded
- boxes holding only `-` or `.`

A box half the normal height gets half the tolerance.

**Worked example.** A row's centre is at y = 500. Normal words are 20 px tall, so with `k = 0.6` they may sit up to 12 px away and still join the row. Now a faded amount `1,250.00` comes back from OCR only 10 px tall, with its centre at y = 508 because the photo is slightly skewed. Its tolerance is 0.6 × 10 = 6 px. It is 8 px away, so it starts a row of its own.

The transaction row has lost its amount. A new row with just `1,250.00` appears below it. The balance check (opening + credits − debits = closing, row by row) fails at that row, and the statement is flagged even though the document is fine.

## The fix: measure against the page, not just the word

The page already tells you how tall a line is. The median box height on the page is a steady estimate, because a few odd boxes do not move a median. Let each box use whichever is larger: its own height, or the page's line height.

```python
from statistics import median

def group_rows(boxes, k=0.6, page_scale=1.0):
    if not boxes:
        return []
    line_h = median(b.h for b in boxes)
    rows = []
    for b in sorted(boxes, key=lambda b: b.cy):
        tol = k * max(b.h, page_scale * line_h)
        if rows and abs(b.cy - rows[-1]["cy"]) <= tol:
            row = rows[-1]
            row["boxes"].append(b)
            row["cy"] = sum(x.cy for x in row["boxes"]) / len(row["boxes"])
        else:
            rows.append({"cy": b.cy, "boxes": [b]})
    return [sorted(r["boxes"], key=lambda b: b.x0) for r in rows]
```

In the example, the faded amount now gets 0.6 × max(10, 20) = 12 px. It is 8 px away, so it joins its row.

Two details matter:

1. **Keep the word's own height as a floor.** Our first try used only the page median. Results got worse. Tall boxes, such as bold headers and merged cells, need their own larger tolerance, and a median-only rule split them in two.
2. **Do not push `page_scale` far above 1.** Dense statements have very little space between lines. Once the tolerance grows past about half a line gap, neighbouring rows start to merge. Sweep the value on your own documents and pick the largest one that makes no document worse.

Pages with a text layer skip this path. They already have reliable lines.

## Measuring a small parser change honestly

The gain from this fix was small. Small gains are where you fool yourself, so we use three habits for every parser change:

- **Compare per document.** Score the same documents before and after. Bootstrap over documents, not rows, to get a confidence interval. Rows inside one statement are not independent.
- **Count documents made worse.** "+0.3 on average" can hide one statement that broke badly. Our bar is zero documents worse.
- **Replay cached OCR.** Running OCR again adds its own noise. With cached boxes, the parser is the only thing that changes.

Row grouping sits upstream of everything a reviewer sees: balances, totals and mismatch flags. Fixes like this are dull, but they decide whether a reviewer trusts the flags.
