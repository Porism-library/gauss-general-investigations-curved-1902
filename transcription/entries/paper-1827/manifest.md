# Manifest: paper-1827, General Investigations of Curved Surfaces

Printed pages 1–44 (PDF 15–58). Entry before: introduction (PDF 9–11); entry after:
abstract-1827 (PDF 59–63). The entry ends at the foot of PDF 58; PDF 59 begins the Abstract.

## 1. Front matter

- PDF 15 (p. 1): facsimile of the Latin title page of 1828 (*Disquisitiones generales circa
  superficies curvas auctore Carolo Friderico Gauss, Societati regiae oblatae d. 8. Octob. 1827;
  Commentationes Societatis Regiae Scientiarum Gottingensis recentiores. Vol. VI. Gottingae
  MDCCCXXVIII; Gottingae typis Dieterichianis MDCCCXXVIII*), all capitals. Kept in the chapter's
  `introduction` as a `blockquote` (`xml:lang="la"`), set in ordinary case.
- PDF 16 (p. 2): blank.
- PDF 17 (p. 3): heading "General Investigations of Curved Surfaces / by / Karl Friedrich Gauss /
  Presented to the Royal Society, October 8, 1827". Title → `title`; author → `<author>Karl
  Friedrich Gauss</author>`; the "Presented ..." line → a paragraph in the `introduction`.
- No abstract, keywords, date beyond the presentation line.

## 2. Divisions

29 numbered articles, each a bare centred numeral, no titles → `section` with `<title/>`,
`xml:id="paper-1827-art-N"` (N = 1..29), each preceded by `<!-- Original: Art. N -->`.

| Art. | PDF pages | Art. | PDF pages |
|---|---|---|---|
| 1 | 17 | 16 | 39 |
| 2 | 17–20 | 17 | 39–40 |
| 3 | 20 | 18 | 40–41 |
| 4 | 20–22 | 19 | 41–42 |
| 5 | 22–23 | 20 | 43–44 |
| 6 | 23–25 | 21 | 45–47 |
| 7 | 25–27 | 22 | 47–49 |
| 8 | 27–29 | 23 | 49–50 |
| 9 | 29–30 | 24 | 50–52 |
| 10 | 30–32 | 25 | 53–54 |
| 11 | 32–34 | 26 | 54–55 |
| 12 | 34–35 | 27 | 56 |
| 13 | 35 | 28 | 56–57 |
| 14 | 35–37 | 29 | 57–58 |
| 15 | 37–39 | | |

## 3. Numbered and unnumbered items

Theorem-like blocks (book numbering: PreTeXt prints 1.x):

| Original | PDF | class | id |
|---|---|---|---|
| Art. 2, VI. Theorem (with "Demonstration") | 18 | theorem, title "VI", proof titled "Demonstration" | paper-1827-art-2-vi |
| Art. 8, "Theorem." (unnumbered) | 29 | theorem | paper-1827-theorem-art-8 |
| Art. 12, "Theorem." (unnumbered; Theorema egregium) | 34 | theorem | paper-1827-theorem-art-12 |
| Art. 15, "Theorem." (unnumbered) | 38 | theorem | paper-1827-theorem-art-15 |
| Art. 16, italic statement with no heading | 39 | theorem | paper-1827-theorem-art-16 |
| Art. 20, italic statement with no heading | 44 | theorem | paper-1827-theorem-art-20 |

Roman-numbered propositions kept as paragraphs beginning "I.", "II.", ... with ids:
Art. 2 I–V, VII → `paper-1827-art-2-i` ... `-v`, `-vii` (VI is the theorem); Art. 8 I–V →
`paper-1827-art-8-i` ... `-v`.

Equations (all `number="yes"`, printed label in an `Original` comment):

| Original | PDF | id |
|---|---|---|
| (1)–(3), Art. 10 | 32 | paper-1827-eq-1 … eq-3 |
| (4)–(9), Art. 11 | 32 | paper-1827-eq-4 … eq-9 |
| (10), Art. 11 | 33 | paper-1827-eq-10 |
| (1)–(6), Art. 22 (numbering restarts) | 47–48 | paper-1827-art22-eq-1 … eq-6 |
| [1]–[7], Art. 24 (printed at the left) | 50–52 | paper-1827-formula-1 … formula-7 |
| [8]–[10], Art. 25 | 54 | paper-1827-formula-8 … formula-10 |
| [11]–[14], Art. 26 | 55 | paper-1827-formula-11 … formula-14 |

Footnote: one, marked *, PDF 50 (Art. 24) → `paper-1827-fn-1`.

Table: the reductions Hohehagen/Brocken/Inselberg, PDF 57 (Art. 28), unnumbered, dot leaders →
bare `tabular`.

## 4. Numbering

Book: chapter-prefixed numbering from the publication file (`blocks level="1"`,
`equations level="1"`). The printed equation labels (three runs: (1)–(10), (1)–(6) again in
Art. 22, [1]–[14]) cannot be kept; all 30 labelled displays get PreTeXt numbers 1.1–1.30 in
order; references use `xref text="global"` so the reader sees the number the display shows, with
the printed label in a comment after each.

## 5. Macros and notation

No new macros. `\cdot` for the low multiplication period; `\partial`, `d`, `\delta` as the
conventions say; `\sqrt{}` over the argument for the old surd; `f^\circ`, `f^{\circ 2}`;
`\operatorname{cosec}`; seconds of arc `''` in math.

## 6. Bibliography

None. No cited works with titles (Euler and Legendre are named only).

## 7. Figures

None.

## 8. Render risks

None beyond standard LaTeX (`\iint`, `\operatorname`, `\tfrac`).

## 9. Unreadable

Nothing unreadable. One heavy-inked digit (PDF 52, [7], last term 1/30 vs 1/80) — see notes.

## 10. What looks wrong in the original (kept as printed)

- PDF 20 (Art. 2): "z, y, z" for x, y, z.
- PDF 41 (Art. 18): fourth line of the chain, "− √(EG − F²) . dp . dθ" (should be − 2√(EG − F²) . dq . dθ).
- PDF 43 (Art. 20): "B will be equal to 180° − θ" (θ° meant).
- PDF 43 (Art. 20): "∬ m dp . dq" (k m dp . dq meant).
- PDF 44 (Art. 20): "∂m/∂q" twice for ∂m/∂p.
- PDF 53 (Art. 25): "− 6p³" for − 6q³.

## 11. Judgments

See notes.md.

## 12. Advice for the authors

None (a 1902 translation).
