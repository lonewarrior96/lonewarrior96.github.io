---
layout: post
title: "When the reviewer asks for more: getting a doctr fix from \"changes requested\" to merged"
description: "Layout regions that ignored `export_as_straight_boxes`, and what we learned from a very good review (mindee/doctr #2258)"
date: 2026-12-05 09:20:00 +0530
author: Vaibhav D A
---

## The problem

doctr is Mindee's open-source OCR library. Among its options, `export_as_straight_boxes=True` promises that every location in the output comes back as a straight 2-point box, `((xmin, ymin), (xmax, ymax))`, even when the model works with rotated polygons inside.

Issue #2257 showed that this was not true for one kind of element. With `assume_straight_pages=False`, `export_as_straight_boxes=True` and a layout model turned on, words, lines, blocks, tables and cells came out as 2-point boxes, but every region in `page.layout` was still a 4-point polygon. Code that unpacks a region the way the docs suggest, `(x0, y0), (x1, y1) = region["geometry"]`, crashed. It happened on plain straight pages too.

## What we found

doctr builds each element type in `DocumentBuilder`. `_build_tables` and `_build_formulas` both looked at `export_as_straight_boxes`. `_build_layout_elements` was the only geometry builder that did not.

The first version of the fix was small. Layout regions go through the existing `_export_geometry` helper with the flag, and the method becomes an instance method so it can read the flag. `KIEDocumentBuilder` inherits it, so key-information pages were fixed too. A new unit test checks both builders with the flag on and off. It fails on `main` with `assert 4 == 2`. The snippet from the issue printed `layout: [..., 4)]` before the fix and `[..., 2)]` after.

## The review

The maintainer, Felix Dittrich, agreed the fix was correct, then requested changes. He had run all 16 combinations of `assume_straight_pages`, `straighten_pages`, `preserve_original_coords` and `export_as_straight_boxes` on a real page, straight, rotated and skewed. His point was that the bug was a symptom of a design gap: the "straight or polygon" decision was made three different ways (tables, formulas and now layout), and coordinate types were mixed (NumPy scalars in some places, Python floats in others).

He asked for three things, with code sketches:
1. **One decision per page, one helper.** The page decides once whether its geometries are straight, and every element (words, KIE predictions, tables, cells, formulas, layout) is exported through `_export_geometry`.
2. **Python floats everywhere,** including the geometries of `Line` and `Block`, which were NumPy arrays in rotated mode.
3. **An end-to-end test on a real page.** The maintainers uploaded a test page with text, headers, formulas, a table and a figure. The test runs the pretrained predictors over all 16 combinations, on the page and on a copy skewed by 5°, and checks the format and type of every geometry.

## What we did

We rebased on `main` and applied all three items as proposed. About an hour after the review, we posted a summary of what changed and how we checked it:
- all 16 end-to-end cases pass;
- `tests/common` gives 906 passed;
- the other model zoo tests give 66 passed;
- ruff and ty are clean.

The final PR touches 6 files (+189, −50) and removes a `cast` and its imports along the way. Felix approved it the next morning ("Thanks 👍🏼") and merged it on 5 December.

## What we took from it

- **A bug in one place often means a rule with no single owner.** Our fix made layout follow the flag. The maintainer's version made it impossible for any element type to drift again. The second is the better fix.
- **"Changes requested" is a gift when it comes with a spec.** Applying it fast and exactly as proposed, then reporting the results, is the shortest path to merge. It is not the moment to defend the first version.
- **Real-page end-to-end tests catch what unit tests can't.** 16 flag combinations times 2 page variants is the matrix where this class of bug lives.

Link: https://github.com/mindee/doctr/pull/2258
