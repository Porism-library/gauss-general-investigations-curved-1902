# Notes: notes-1825 (Notes on the Paper of 1825, pp. 111-114, PDF 125-128)

## What was done

- Pass 1: read the four page images and the OCR; manifest in `manifest.md`.
- Pass 2: wrote `source/entries/notes-1825.ptx`. Prose from the OCR checked against
  zooms of every paragraph; all mathematics read from zooms (150-300 dpi). One figure
  cropped (`assets/notes-1825-figure-1.pdf/.svg`, PDF 128, box 413 87 143 112 pt).
- Pass 3: `./scan validate` clean; every reference has its target.
- Display count per page matches the scan: p. 112 (PDF 126) 7, p. 113 (PDF 127) 6,
  p. 114 (PDF 128) 6.
- Nothing left out: the entry fills PDF 125-128 from its heading on; `left-out.yml` not needed.
- No macros added.

## Structure (judgments to check)

- Each note ("Art. N, p. P, l. L.") is one `p` with the locator as its first words; the
  long note "Art. 15, p. 103, l. 10 and the following" is split into three `p`s around the
  figure (PDF 127-128) – paragraph breaks are not printed there except at the "Since λ, μ"
  paragraph; the break before "Then from the first formula" is mine, made to place the figure.
- Stäckel's remark (PDF 125) is a `blockquote` with the printed quotation marks as `<q>` and
  the flush-right line "Remark by Stäckel, Gauss's Works, vol. VIII, p. 443." as `attribution`.
  "VIII" is small-capital "viii" in print. *Neue allgemeine Untersuchungen über die krummen
  Flächen* and *Disquisitiones* (italic) are `pubtitle`; so is "Gauss's Works" (roman in print).
- The general theorem in the note "Art. 15, p. 104, l. 12" (PDF 128) is printed as a plain
  indented paragraph; marked up as `theorem` per the standing rule (PreTeXt adds a heading).
- The figure (PDF 128) has no caption or number in print; given an empty `caption`.
  Its labels are Fraktur 𝔏 while the text writes italic L.
- `term`: "zenith" (italic in print) and "spherical representation" (plain) in the note
  Art. 16 (PDF 128); the second is my judgment (it names the same thing).

## Hand labels

Displays (1), (2) on PDF 126-127 and a second (1) on PDF 128 are local to their notes:
written `\tag{1}`, `\tag{2}`, `\tag{1}`, ids `notes-1825-eq-1`, `-eq-2`, `-eq-1b`; the
references "From (1) and (2)" and "from (1)" are `xref text="custom"`.

## References

- Into paper-1827 (already transcribed): "Art. 11", "Art. 20" in Stäckel's remark →
  `paper-1827-art-11`, `paper-1827-art-20`; "(see page 6)" → `paper-1827-art-2-vii`
  (paragraph VII of Art. 2, which runs across page 6, where the triangle formula is).
- Into paper-1825 (not yet transcribed): every note's "Art. N" and "p. P" carries an
  `<!-- XREF: paper-1825, ... -->` comment; also "page 89, line 10", "top of page 89",
  "figures on page 102", "page 103" (twice), "[9] page 107".
- "the note at the top of this page" (PDF 126, note Art. 14, p. 100) → xref with text
  "this page" to the note `notes-1825-art7-ll14`, which ends at the top of p. 112.

## Looks wrong in the original (kept as printed)

- PDF 126, display (1): begins with "=" and nothing to its left; its restatement on PDF 127
  ("From (1) and (2)") begins with "−". Zoomed at 300 dpi: clearly "=". Comment in source.

## Faint or broken marks

- PDF 128, display (1): a stray vertical mark between L'₁ and L' in "Area LL'₁L'L";
  read as LL'₁L'L (as in the final display). Comment in source.
- PDF 127, "direc." at a line end: a broken hyphen; joined as "direction".

## For the reviewer

- a / α (convention not settled): PDF 126, notes Art. 11 p. 93 and p. 94: all read as
  Greek α (with β, γ; upright, heavier glyph in zoom): (αβ' + αβ'), (α'β + αβ'),
  coordinates α, β, γ; α', β', γ', and αβ' − βα' (twice).
- One long display on PDF 128 ("ψ' − ψ − (φ' − φ) − (χ₁ − χ) = ...") is broken into two
  lines here because of its width (one line in print).
- Multiplication period "sin LL' . sin L'" (PDF 126) set as `\cdot`, as paper-1827 does.

## Renumbered divisions

None.

## Conventions to add

- The low multiplication period is `\cdot` (already the practice in paper-1827).
