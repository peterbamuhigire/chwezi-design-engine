# Fixed-brief comparisons

The original frozen scores, first experiment and final replay each use the same seven-line rubric. A score of 0 denotes an absent or incorrect element, 1 partial and 2 supported. Null criteria were excluded from that item’s mean. All composite publications are capped at 65. No human has reviewed the UX or art. Each image link in the [review packet](review.html) opens its full viewport, square crop and greyscale thumbnail. Read the cap alongside the dated raw measurements.

| Case | Frozen raw | First experiment raw | Final raw | Published before / final | Blind preference on final pair |
|---|---:|---:|---:|---|---|
| U1 | 78.57 | 85.71 | 78.57 | 65.00 / 65.00 | baseline |
| U2 | 92.86 | 92.86 | 92.86 | 65.00 / 65.00 | baseline |
| U7 | 85.71 | 92.86 | 92.86 | 65.00 / 65.00 | final replay |
| A1 | 100.00 | 92.86 (corrected viewport) | 85.71 | 65.00 / 65.00 | final replay |
| A3 | 92.86 | 92.86 | 85.71 | 65.00 / 65.00 | baseline |
| A4 | 92.86 | 92.86 | 92.86 | 65.00 / 65.00 | baseline |
| A5 | 85.71 | 85.71 | 85.71 | 65.00 / 65.00 | final replay |
| A6 | 78.57 | 92.86 | 78.57 | 65.00 / 65.00 | baseline |

[Frozen originals](before/items.json) · [First experiment, including rejected output](after/items.json) · [Final replay](final/items.json) · [Anonymous paired comparisons](paired-decisions.json) · [Final render checks and exit status](final/output-checks.json).

Separate sessions generated each proposal using the same local route filenames, input brief, fonts and renderer. Other sessions reviewed the output with its original handoff and observed measurements. The paired session saw two anonymised images in random order. A different result on identical route hashes is sampling variation. A grey thumbnail or a successful structural check does not establish artistic merit, native-language quality or real-world usability.

### Viewport and reference checks

In the first hero experiment, moving keyboard focus scrolled 290 CSS pixels before the screenshot. The first-round score of 64.29 describes that scrolled view and is excluded from quality comparisons. Reopening exactly the same HTML at page top gave 92.86. [Corrected proof and assessment](supplement/corrected-first-hero/items.json). The original frozen and final hero captures start at page top.

Two additional matched-context runs included the complete illustration-system reference on both sides. [Original reference](supplement/reference-before/items.json) · [First candidate reference](supplement/reference-after/items.json). The initial candidate improved A6 from 78.57 to 92.86, while A5 declined from 78.57 to 64.29. The [narrowed art experiment](supplement/narrowed-art-before-rollback/items.json) then scored below the frozen A6. The five final art cases were rerun on the restored original route; apparent gains or losses in that subset are sampling variation.
