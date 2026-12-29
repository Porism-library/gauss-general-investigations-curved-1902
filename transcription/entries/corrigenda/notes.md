# Notes: Corrigenda et addenda (entry `corrigenda`, PDF 141)

## What was done
- Read `SKILL.md`, `references/scans.md`, `references/pitfalls.md`, `transcription/conventions.md` and the survey.
- Pass 1: looked at the page image and the OCR (`./scan pagetext 141 141`). Wrote `manifest.md`.
- Pass 2: transcribed the page into `source/entries/corrigenda.ptx`. Took the prose from the OCR and checked it against zooms `top`, `bottom`, `gq` and `qp` in `zoom/`. Took the mathematics from the zooms.
  - OCR misreadings fixed: "1." for "l." (line), "#" for *E*, "v (E@G—F’)" for √(EG−F²), "dé" for dθ, "gq" for *q*.
- Pass 3: `./scan validate` is clean. Every reference has its target.
  - The one validation warning was about a typographic apostrophe in "Liouville's". I replaced it with a plain `'`.

## Counts
- Five paragraphs.
- No displays on the page and none in the file.
- No figures, footnotes or citations of published works.

## References (for the linking script)
- "Art. 11/18/19/22/24" are `xref`s to `paper-1827-art-N`.
- Each "p. P, l. L" is followed by an `XREF` comment that names `paper-1827`, the article, the page with its PDF number, and the line. These pages were checked against the page comments in `paper-1827.ptx`.
- "Note on Art. 23, p. 55, l. 2 fr. bot." points into `notes-1827`, which isn't transcribed yet. It has two XREF comments: one for the note on Art. 23, and one for page 55 (PDF 69), line 2 from the bottom.
- The page reference in each item ("p. 20, l. 6") was kept as plain text with a comment, not linked. The pages lie in another entry, and the line can't be targeted.

## Judgments for the reviewer
- The page comment `<!-- page [127] (PDF 141) -->` is placed before the `title`, because the page begins with the heading. Page [127] is the page map's inferred number: the scan prints no number on this page.
- The italic letters in "For *g* read *q*" (Art. 19), "have *q* for *p*" (Art. 22/24) and "For *p* read *q*" (note on Art. 23) were read on 300-dpi zooms. The descender shapes are clear.
- The low dots in √(EG−F²) . dp . dθ are written `\cdot`, as `paper-1827.ptx` does.

## Unreadable / looks wrong in the original
Nothing.

## Renumbered divisions
None.

## Conventions to add
None.
