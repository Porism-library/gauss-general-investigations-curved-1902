# Notes: abstract-1827

## What was done
- Pass 1: read PDF 59–63 with the OCR text, and wrote manifest.md.
- Pass 2: wrote the prose from the OCR, checked against each page image, with zooms of each italic passage, each formula and each doubtful word. Wrote the mathematics from zooms. Placed page comments for pp. 45–49.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays: PDF 61 has 1 and the file has 1. PDF 63 has 1 (three lines) and the file has 1 with 3 `mrow`s. The other pages have none.
- There is one footnote (PDF 63), with no figures, no numbered items and no new macros.

## Judgments for the reviewer
- **Title** (PDF 59): printed all in capitals with a final full stop. It is set in ordinary case, using the title already in the placeholder. "Disquisitiones generales circa superficies curvas" is left upright in the title, as the placeholder had it.
- **No byline** (PDF 59): there is no `<author>`, because the page prints none and `job.yml` lists none. A comment in the file says so.
- **Source line** (PDF 59): "Göttingische gelehrte Anzeigen. No. 177. Pages 1761–1768. 1827. November 5." is printed in small capitals between two rules. It is a plain `p` with the journal name in `<pubtitle>`, in ordinary case.
- **Centred italic title of the paper** (PDF 59): it is its own `p`, in `em`, wrapped in an `xref` to `paper-1827` (the paper it names). `xml:lang` is not allowed on `em`, so the Latin is not marked as Latin. The final full stop is kept inside the italics as printed.
- **Theorems in the prose** (PDF 61 "the remarkable theorem: If a curved surface …", "Upon a curved surface …"; PDF 62 the italic angle-excess theorem): they are run into the paragraphs, not set apart as theorems, so they stay prose. The PDF 62 sentence is italic on the page and is `em`.
- **α, β, γ** (PDF 63, the measures of curvature at the vertices, in the text and in all three display lines): the conventions say to flag each a/α. These are the heavier upright Greek form, and they are a family with β, γ and distinct from the sides *a, b, c* in the same line, so they are `\alpha`. They occur 1 time in the text, 1 time in the ⅓ expression, and 3 times in the display (PDF 63).
- **Radicals with parentheses** (PDF 61 ×2, PDF 62 ×1): printed "√(dx² + dy² + dz²)" and "√(E dp² + 2 F dp . dq + G dq²)". Following the book's convention and paper-1827 (e.g. its `\sqrt{E\, dp^2 + 2F\, dp \cdot dq + G\, dq^2}`), they are written as `\sqrt{...}` over the bracketed argument, without the parentheses.
- **Dot of multiplication**: "dp . dq" and "∂x . ∂y" become `\cdot`, as in paper-1827.
- **Fractions**: the small fractions ⅓ (PDF 63, in the text) and 1/12 (in the display) are `\tfrac`.
- **Seconds of arc** (PDF 63): "4″.95113" etc. are `4''.95113`, and the angle 57° 17′ 45″ (PDF 62) is `57^\circ\, 17'\, 45''`.
- **Small-capital names**: Euler (PDF 61) and Legendre (PDF 63) are set in ordinary case, as paper-1827 does for Euler.
- **Line-end hyphens**: these were joined: concerned, constantly, generally, magnitudes, surface, different, numerator, analogous, curvature, justified, function, developed, mentioned, investigation, generalization, geometrical, corresponding, expressions, kilometers. "non-spherical" (PDF 63, broken after "non-") keeps its hyphen, because the word is a hyphenated compound and occurs only there.

## Faint or broken marks
- PDF 60, line 1: "surface" has a broken f and looks like "surtace". It is transcribed "surface", with a comment.

## Looks wrong in the original
- Nothing. The OCR errors "farther" (PDF 59, the page prints "further"), "imtegral", "auciliary", "Zhe", "1s", "6, ¢" and others were read on the image and are not the printer's.

## Unreadable
- None.

## Renumbered divisions
- None.

## Conventions to add
- An inline old surd followed by a parenthesised argument, "√(…)", is written `\sqrt{…}` without the parentheses (this matches paper-1827's practice). The reviewers may want this stated in conventions.md.
- The printed dot of multiplication between differentials ("dp . dq", "∂x . ∂y") is `\cdot` (paper-1827's practice).
