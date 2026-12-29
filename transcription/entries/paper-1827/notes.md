# Notes: paper-1827, General Investigations of Curved Surfaces (printed pp. 1–44, PDF 15–58)

## What was done

- Pass 1: read every page image (PDF 15–58) beside the OCR text; manifest in `manifest.md`.
- Pass 2: transcribed the whole entry into `source/entries/paper-1827.ptx`, prose from the OCR
  checked line by line against the page images, all mathematics from the images, with zooms
  (300–600 dpi) of every dense display: Arts. 9–11, 14–15, 18, 21–22 and all the series of
  Arts. 24–29. Zooms are in `transcription/entries/paper-1827/zoom/`.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Page comments `<!-- page N (PDF M) -->` for pp. 1–44 (p. 2 is blank and is marked as such).
- Displays counted page by page against the scan (for example PDF 18: 7, PDF 21: 10, PDF 33: 10,
  PDF 55: 9). Each display on the page is one `md`. Three displays cross a page break (PDF 31/32 C³T | C³U,V,
  set as two `md`; PDF 40/41 δs and PDF 47/48 equations (1)–(4), each one `md` with the page
  comment between its `mrow`s).

## Structure and markup decisions (reviewer, please check)

- **Latin facsimile title page (PDF 15).** Part of the entry's pages, so it is kept, in the
  chapter's `introduction`, as a `blockquote xml:lang="la"` of five paragraphs (one for each group
  of lines), set in ordinary case instead of capitals. The English heading on PDF 17 gives the
  chapter `title` and `<author>Karl Friedrich Gauss</author>` (the byline "by Karl Friedrich
  Gauss"); "Presented to the Royal Society, October 8, 1827" is a paragraph in the introduction.
- **Articles** 1–29 are `section`s with an empty `<title/>` (ids `paper-1827-art-N`).
- **Theorems.** Art. 2 VI ("VI. Theorem.") is a `theorem` titled "VI", with its "Demonstration"
  as a `proof` titled "Demonstration". The paragraph after it ("But as there are for each great circle two
  branches ...", PDF 19) is kept outside the proof as a plain paragraph. The unheaded "Theorem."
  blocks of Arts. 8, 12, 15 are `theorem`s, and so are the italic statements with no heading in Art. 16
  (PDF 39, run into the paragraph after "which we state as follows:") and Art. 20 (PDF 44). The
  paragraph in each case ends with the lead-in words ("whence we have the", "leads of itself to
  the remarkable", "From this follows the"), as printed. The argument after the Art. 15 theorem
  is plain paragraphs, since no "Demonstration" is printed.
- **Italic sentence kept as `em`, not a block:** Art. 12, PDF 35, "Also it is evident that *any
  finite part whatever ... another surface.*": the italic clause is part of the sentence, so it
  stays `em` and is not a corollary block. A reviewer may prefer a `corollary`.
- **Roman-numbered propositions** (Art. 2 I–V, VII; Art. 8 I–V) are paragraphs starting
  "I." ... with ids (`paper-1827-art-2-vii` etc.), so that "Art. 2 (VII)" (PDF 22), "V" (PDF 19) and
  "I. and II." (PDF 28) are `xref`s with custom text.
- **Equation numbers.** This is a book, so PreTeXt numbers the 30 labelled displays 1.1–1.30 in order,
  across the printed runs (1)–(10) [Arts. 10–11], (1)–(6) again [Art. 22], and [1]–[14] [Arts.
  24–26, labels printed at the left]. Each has an `Original` comment with its printed label. The
  printed references ("equations 1, 4, 7", "equation (10)", "equations (5), (6)", "series
  [2]", "formula [14]", ...) are `xref text="global"`, so the reader sees the number the display
  shows, with the printed label in a comment after each xref. If the book is to keep printed numbers,
  these become `\tag{...}`/custom xrefs: ids `paper-1827-eq-1..10`, `paper-1827-art22-eq-1..6`,
  `paper-1827-formula-1..14`.
- **Dot leaders** after equation labels (Arts. 10, 11, 22) and in the table of reductions (PDF 57)
  are typography and are left out. The table is a bare `tabular`.
- **Footnote** (PDF 50, mark *): `paper-1827-fn-1`.

## What looks wrong in the original (kept as printed, each with an `As printed` comment)

All confirmed on zooms; none is an OCR artefact.

1. PDF 20, Art. 2: "coordinates are *z*, *y*, *z*; x′, y′, z′; …": the first letter is a clear
   italic z (x meant).
2. PDF 41, Art. 18: fourth line of the chain, "− √(EG − F²) . dp . dθ". The lines before and after
   give "− 2√(EG − F²) . dq . dθ".
3. PDF 43, Art. 20: "B will be equal to 180° − θ". No degree mark on the θ (θ° meant; compare
   θ° = π − B just below).
4. PDF 43, Art. 20: "∬ m dp . dq". The integrand should be k m dp . dq (∫k dσ with dσ = m dp . dq).
5. PDF 44, Art. 20: "the value of ∂m/∂q for p = 0" and the display "∂m/∂q . dq = − dθ". Both are
   clearly ∂q on the page; Art. 19 gives ∂m/∂p. The Corrigenda (PDF 141) may list these; not
   checked, since it is another entry.
6. PDF 53, Art. 25: in the second σ formula, "− 6p³" (a clear p). Expanding the first σ formula
   with c sin B from [2] gives − 6q³.

## Readings a reviewer should check

- **a / α (conventions: flag each occurrence).** Written α wherever the family α, β, γ (δ) is
  meant: Art. 10–11 (PDF 30–33: second derivatives α, α′, α″ and everything built from them; on
  zooms at 400 dpi the α is visibly rounder and upright beside the slanted italic a of a, a′, e.g.
  "c α′", "c′ α", "a′ γ" on PDF 31). Art. 21–22 (PDF 45–47: coefficients α, β, γ, δ). In Arts.
  25–29 (PDF 53–58) α is the measure of curvature at A. **Doubtful glyph:** PDF 54 top, the line
  "α = − 2f°" prints a letter that looks like italic a. It is read as α, since α, β, γ are the
  curvatures at A, B, C, and there is a comment in the source. PDF 46, the first row "α = √(E/E′) ..." also looks
  closer to italic a and is read as α.
- **Small fraction digits 3 / 6 / 8** in the series of Arts. 24–26 (PDF 50–55) are very small and
  look alike. Each was read by shape at 500–600 dpi; the readings agree with the sums the text
  states (e.g. [11]+[12]+[13] give exactly the f″, g′, h°, f°² coefficients of [14]; 1/6 + 1/12 +
  1/12 = 1/3). Places worth a glance: [4] "2/3 f°" (PDF 51), [5] "1/3 f°", "1/6 f′"; [6]
  "(1/2 f″ − 1/6 f°²)", "(h° − 1/3 f°²)" (PDF 52); [12] "1/6 β", [13] "1/6 γ", [14] "1/3 f°²"
  (PDF 55); c sin B "1/3 f°" (PDF 53).
- **PDF 52, [7], last term "(1/10 h° − 1/30 f°²) pq⁵":** the denominator is heavily inked and
  could be read 80 (the exponent 2 beside it also looks like an 8). It is read as 30, like the
  "1/30 f″" in the first line of the same formula. There is a comment in the source.
- **Short radicals** "√EG" (PDF 39, 42), "√EG′, √GG′, √EE′, √GE′, √EG, √E′G′" (PDF 46) are read
  as covering the whole product, which the mathematics requires (√(EG − F²) with F = 0, and so on). There is a
  comment at each.
- **PDF 37:** "ξ′, η,′ ζ′": the prime of η is printed after the comma. Read as η′ (a faint
  typographic slip, with a comment).
- **PDF 48, equation (6):** the last ∂ is broken (it looks like a c). Read as ∂, with a comment.
- **PDF 34:** a reader's pencil line crosses the big formula of Art. 11. It is not transcribed, and there is a comment.
- **PDF 24 (Art. 6):** "corres-/pond" at a line end is written "correspond", the entry's spelling.
  "interpretation ?" (PDF 24) is set without the space before "?".

## Conventions to add

- **Low multiplication period** ("ds . cos (1)λ", "dp . dq", "cos t . cos t″") → `\cdot`
  throughout. The survey left the choice open, and this entry uses `\cdot` consistently.
- **cosec** → `\operatorname{cosec}` (PDF 38).
- **Seconds of arc** ("14″.85348", "−4″.95113") → math `14''.85348`.
- **Small printed fractions** inside series (½, ⅓, 1/120 …) → `\tfrac{}{}`. Built-up fractions
  → `\frac`.
- **Degree mark on coefficients** (f°, g°, h°, θ°) → `^\circ`, and f°² → `f^{\circ 2}`, as the survey
  says.
- **Bracketed series labels** [1]–[14] and parenthesized labels: in this book they are numbered by
  PreTeXt (`number="yes"`) and referenced with `xref text="global"` (see above). Other entries
  (Notes, 1825 paper) should do the same unless the reviewers decide to keep printed numbers.

## Renumbered divisions

None renumbered in label: Arts. 1–29 are sections 1.1–1.29 (`paper-1827-art-1` …
`paper-1827-art-29`). The Notes (notes-1827) cite "Art. N, p. P, l. L". Art. N is
`paper-1827-art-N`; the page comments locate p. P.

## Not done here

HTML/PDF builds (left to the worker and reviewer, as instructed).
