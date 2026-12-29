# Notes: paper-1825, New General Investigations of Curved Surfaces [1825]

PDF 93–124, printed pages 79–110. Transcribed into `source/entries/paper-1825.ptx`; manifest in
`manifest.md`. `./scan validate`: clean, every reference has its target.

## What was done

- Pass 1: read every page image with `./scan pagetext`; manifest written.
- Pass 2: prose from the OCR checked against the page images; every formula read from the page images,
  with zooms (300–600 dpi) of the dense ones (PDF 98, 99, 102, 103, 106, 107, 108, 110, 111, 114, 115, 116,
  117, 120, 122, 123, 124). Page comments `<!-- page N (PDF M) -->` at every printed page.
- Structure: the German title page (p. 79), the English heading and the opening paragraph (p. 81) are the
  chapter's `introduction`; Arts. 1–18 are `section`s with `<title/>` (ids `paper-1825-art-N`), as in
  paper-1827. Displays counted page by page against the scan.
- Figures: two crops, `assets/paper-1825-figure-1` (PDF 116) and `-figure-2` (PDF 117), uncaptioned
  (the page prints no caption), with descriptions. Not redrawn.
- Nothing left out: the entry fills PDF 93–124 from its title page to the end of Art. 18; the next entry
  (Notes) begins on PDF 125. No `left-out.yml` needed.

## Looks wrong in the original (kept as printed, each with an `As printed` comment)

1. PDF 102 (p. 88), Art. 7, proof of the new theorem: the first line of the "Therefore" display ends
   `cos L'L''`; the statement and the list just above have `cos L'L'''`. Confirmed at 433 dpi.
2. PDF 103 (p. 89), Art. 7, the three-line display `sin L'L'' . sin LL'' . sin L' = …`: the third line
   reads `sin L'L'' . sin L'L'' . sin L` (the same factor twice), and the factors of the first two lines
   do not give the sine law either. The translators' Notes (note on p. 89, ll. 14–21, in notes-1825) say
   the statement is incorrect and give the corrected form; it is Gauss's own. Kept as printed.
3. PDF 106 (p. 92), Art. 9: the first denominator reads `−ξ't − η'μ + ζ'` with a Greek μ (it has a
   descender, at 600 dpi); the line before has `u`.
4. PDF 109 (p. 95), Art. 11: "non-uniformily curved" (a misprint for "non-uniformly"). Confirmed on a zoom.
5. PDF 122 (p. 108), Art. 18: the third of `∂ξ'/∂s, ∂η'/∂s, dζ'/∂s` has an italic d, not ∂.

Also noticed, not marked as a misprint: PDF 110 (p. 96), Art. 11 ends "the very same expression which we
have found at the end of the preceding article", although that expression is earlier in the same Art. 11
(there is no article heading between). Kept as printed; the page shows no article number there.
PDF 123 (p. 109): `= m p' (ξ'X + η'Y + ζ'Z)` is kept as printed (the factor is zero either way).

## Faint marks read at their sensible reading (no question for a person)

- PDF 98, 99, 100: the exponent 3/2 is a tiny slashed fraction; written `^{3/2}` (the mathematics
  requires it; comment at its first use).
- PDF 108 (last display of Art. 11's first part) and PDF 110 (last line of the ω display): the small
  superscript 2's on `B`, `U` and the denominators look like 3's at every zoom; read as 2, as in the
  lines above (comments in the file).
- PDF 106: the comma after "just found" has a speck above it; read as a comma (comment).

## Judgments for the reviewer

- **α vs a** (convention unsettled for the book): in this paper the two are easy to tell apart. PDF 96
  (Art. 2) prints italic `a, a', l` for points on the curve and bold upright `α, α', λ, Λ` for directions
  in the same lines; the Greek is clearly a different, upright, heavier letter (zoom `p96a`). The coordinates
  `α, β, γ; α', β', γ'` of Art. 11 (PDF 107, zoom `p107a`) and of 𝔏 in Art. 13 (PDF 113) have the same
  upright Greek form. All are written `\alpha`. No italic `a` appears in those places.
- **p vs ρ**: Art. 4 (PDF 99) and Art. 8 (PDF 104) use ρ for the normal (`δρ`); Art. 13 (PDF 113–114)
  uses ρ for the radius of curvature; Art. 17–18 (PDF 120, 122–124) use italic `p` (and `p'`), read on a
  zoom (`p120b`). Kept as printed.
- **Fraktur 𝔏** (Arts. 9, 10, 13; PDF 105, 106, 112, 113) written `\mathfrak{L}`, per the conventions.
  The figures label their points with the same script letter while the text of Art. 15 writes italic `L`;
  the crops keep the figures as printed.
- **Theorems without heading.** The new theorem of Art. 7 (PDF 102) and the five quoted statements (Arts.
  11, 15, 16 twice, 17) are unnumbered `theorem` blocks, per the standing rule; the quoted ones keep their
  quotation marks as `<q>`. In Art. 16 (PDF 119), the formula after the second quoted theorem ("or
  (∂²z/∂x∂y)² − … = 0, which criterion …") stands outside the closing quotation mark, so it is in the
  paragraph after the theorem.
- **Art. 7's 1)–6)** and Art. 4's I.–III. are paragraphs with ids (not theorem blocks), as paper-1827 does
  for its Art. 2, I.–V. "[Theorem] 6, Art. 7" (PDF 108) links to `paper-1825-art-7-6`; "the theorem of
  Art. 7" (PDF 114) links to the article.
- **Equation numbers** (Art. 18, PDF 121–122): (1)–(8) and [9]–[11] are printed at the left; they form one
  run 1–11, so each has `number="yes"` and an `Original` comment (PreTeXt prints them chapter-prefixed, as
  in paper-1827). [9]–[11] are each a braced group of three lines with one label, written as one `mrow`
  with `\left\{\begin{aligned}…\end{aligned}\right.`. References "(7)", "(8)", "(2) and (4)", "10" are
  `xref`s with the printed text.
- **The footnote** on PDF 123 sets two formulas on lines of their own; a PreTeXt `fn` holds no display, so
  they are inline `m` (comment in the file).
- **Line-end hyphens**: "non-" / "uniformly" (PDF 96) is written "non-uniformly", following the entry's
  mid-line "non-uniformily" (PDF 109). Other broken words joined ("shortest", "development", "treatment").
- **Terms**: amplitude, uniformly curved, measure of curvature, curvature, non-uniformly curved, mean
  curvature, radius of curvature, concave toward the right, convex toward the left (Art. 2); upper, lower
  (Art. 8); measure of the amplitude, measure of curvature, uniform, non-uniformily curved (Art. 11);
  measure of curvature of the curved line upon the curved surface, radius of curvature (Art. 13).
- **Title page**: "Gauss's Works" is a `pubtitle`; "Pages 408-443" with an en dash.

## Renumbered divisions

None. The articles are sections numbered 1–18 within the chapter, as printed (PreTeXt prefixes the chapter
number, as for paper-1827).

## Conventions to add

- In the Paper of 1825, Greek α, β, γ (directions and coordinates, Arts. 2, 11, 13) and italic a (points,
  Art. 2) are clearly different glyphs (PDF 96, 107): this may help settle the book's a/α rule.
- The exponent 3/2, printed as a tiny slashed fraction (PDF 98–100), written `^{3/2}`.
- Braced groups of equations with one label (PDF 121–122): one `mrow` with
  `\left\{\begin{aligned}…\end{aligned}\right.`.
