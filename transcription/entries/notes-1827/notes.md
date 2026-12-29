# Notes: notes-1827 (Notes on the Paper of 1827), printed pp. 51-78, PDF 65-92

## What was done

- Read the skill's SKILL.md, references/scans.md and pitfalls.md; the book's conventions.md,
  survey.yml, and the transcribed paper-1827.ptx (for its article and formula ids).
- Pass 1: manifest in `manifest.md`.
- Pass 2: every page looked at whole, then every display zoomed (205-300 dpi, 600 dpi where
  a digit or a sign was in doubt). Prose from `./scan pagetext`, checked against the images.
  All mathematics was read from the images; the OCR of the series pages is useless.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Figures cropped: `notes-1827-figure-1`, `-2` (PDF 65, the two figures for Theorems VI and
  VII, side by side), `-3` (PDF 69, the figure for Art. 23 and following). The original gives
  them no captions or labels; each `figure` has an empty `caption` and a `description`.
  The point labels in figures 1 and 2 are illegible at this resolution.

## Structure and markup decisions (for the reviewer)

- No divisions. Each note is one or more `p`s; the printed key ("Art. 2, p. 4, l. 14.")
  stays as text at the head of the note. "Art. N" is an `xref` to `paper-1827-art-N`;
  the page and line part is followed by an `<!-- XREF: paper-1827, Art. N, page P (PDF Q), ... -->`
  comment (page references into another entry). The first paragraph of each note has an
  `xml:id` (`notes-1827-art2-p4-l14`, `notes-1827-f7` for "Derivation of formula [7]", etc.).
- Formula references: [1]-[14] in the headings "Derivation of formula [k]" and references
  that cite "page 36/37/38/40" point to the paper's formulas (`paper-1827-formula-k`);
  references that cite pages 57/58 (or that plainly mean the series just derived) point to
  this entry's own displays (`notes-1827-formula-k`).
- References to "n on page 36" (the series for n at the end of Art. 23) and to "the
  beginning of Art. 24, p. 36" have no target id in paper-1827; they keep the printed words
  with an XREF comment.
- Every display label is a hand tag: (1), (2), ... restart in each derivation, and the
  bracketed formula labels are `\tag{[k]}`. Ids: `notes-1827-fK-eqN` (display (N) in the
  derivation of formula [K]; `f8-eq1` for [8]-[10]; `s-eq1`, `s-eq2` in the note on Art. 29),
  `notes-1827-formula-K`. References to them are `xref text="custom"` with the printed words
  ("(4) on page 58").
- Multi-column series layouts (columns of terms aligned under each other) are reproduced
  line by line as printed, with `\qquad` indents; exact column alignment is not kept.
- Wangerin's quotation in the note on Art. 5 (PDF 66) runs across two displays, so its
  marks are `<lq/>` ... `<rq/>` instead of `<q>`.
- Legendre's statement (PDF 91), set in italic, is a paragraph in `<em>`.
- "situs" (PDF 65, italic) is `<foreign xml:lang="la">`.
- Multiplication shown by a low period (". dp", "cos φ . r'") is written `\,.\,`; a centred
  dot is `\cdot`.
- Terms: none. "the so-called mean curvature" (PDF 66) is a mention, not a definition.

## Looks wrong in the original (kept as printed, each with an `As printed` comment)

- PDF 66 (p. 52): "con-" at a line end and "considerations" on the next line ("simpler
  con-considerations"), kept as "con-considerations".
- PDF 68 (p. 54): in the formula of the note on Art. 21 the numerator reads EG − F'² (with
  a prime), confirmed at 600 dpi; the paper has EG − F².
- PDF 69 (p. 55): the left side of the second display of the derivation of [1] is printed
  (∂(r²)/∂p)²; (∂(r²)/∂q)² is meant.
- PDF 72 (p. 58): last line of display (5), no sign before 3/2 g° p q³ (600 dpi zoom).
- PDF 75 (p. 61): display (1) of the derivation of [6], no sign before 3 g° q².
- PDF 76 (p. 62): the big display: no sign before q ∂R₁/∂q at the start of its second line;
  in its last line "5/4 f° p² q² ∂R₁/∂p" (600 dpi), where display (5) has 5/4 f'.
- PDF 85 (p. 71) and PDF 90 (p. 76): "correct terms of the fifth degree" (no "to").
- PDF 86 (p. 72): display (4), last line: the coefficient of h° reads 2/5 (600 dpi; the
  numerator matches the page's 2s, not its 3s); formula [2] and the analogous display (4)
  on p. 74 (PDF 88) have 3/5. **Reviewer: this changes the mathematics; please confirm the
  reading on the scan.**
- PDF 92 (p. 78): the last formula reads σ = 1 + α/24 (a² + b² + c²) = √(...); the left side
  should be σ/σ* (Art. 29 has σ = σ*(1 + α/24 (a² + b² + c²))).

## Faint or broken marks (kept at their sensible reading, with a comment)

- PDF 65: the last "sin" of the display in the note on Art. 2, p. 4, l. 3 fr. bot. is
  printed in italic ("sin t'' *sin* t'''").
- PDF 80, 81: a speck after the "1" in "(1. −" (display (1)) and "(1. +" (formula [8]).
- PDF 83: a speck between 5 and q'² in display (13).
- PDF 78: the ∂ of ∂R₅/∂q in display (2) is broken (looks like a c); read ∂.
- PDF 91: in "f' = g° = f'' = g' = 0" the f of f'' is broken (looks like a j).
- OCR "[set sideways on the page: ...]" lines on PDF 75, 79, 80, 85, 92 are the OCR's
  rotated re-reading of parts of this entry's displays (noise), not separate text; nothing
  is left out, so there is no `left-out.yml`.

## a / α (convention not settled: every occurrence flagged)

Read as Greek α (bold, upright, in the family α, β, γ, δ) on the zooms:
- PDF 68: cos α, cos α' (direction cosines with β, γ) in the note on Art. 17; αδ, αγ in the
  formula of the note on Art. 21.
- PDF 81: α = −2f°; α in the σ series and in formula [8]; "for B, α, β, a ... A, β, α, b".
- PDF 85: "substitute ... α, β, γ"; 1/6 α in formula [11].
- PDF 87: "σ, α, β, γ"; 1/12 α in formula [12].
- PDF 90: 1/12 α in [13]; 1/3 α in [14]; "σ, α, β, γ" twice.
- PDF 91-92: (2α + β + γ) throughout; α/6, α/12, α/24; "terms containing α² and α³";
  α = β = γ.
Read as italic a (slanted, the side a = q − q'): PDF 81 "a for q − q'", 3a², 9ac cos B;
PDF 85 "A + ap(...)", "2σ = ap(...)"; PDF 90 "+ ½ ap(...)"; a² throughout.

## Renumbered divisions

None.

## Conventions to add

- Bracketed formula labels [k] are hand tags `\tag{[k]}`; parenthesized local labels restart
  in each derivation and are `\tag{N}`.
- A low multiplication period is `\,.\,`; a centred dot `\cdot`.
- A quotation that spans displays uses `<lq/>`/`<rq/>`.

## Not settled / for the reviewer

- PDF 86 coefficient 2/5 h° (above).
- The a/α readings (above), per the unsettled convention.
- Fractions in the series are tiny (numerators 1-3 mm); all were read at 205-300 dpi and
  the doubtful ones at 600 dpi. 3 and 8 look alike in this face; each was read in context of
  the glyph, not computed. Places where an apparent 8 was read as 3: PDF 73 (4/3 f° in the
  big display), PDF 79 (1/3 f' p q³ in display (5)).
