# Notes: Bibliography (entry `bibliography`, PDF 129–140)

## What was done

- Read the skill's SKILL.md, scans.md, pitfalls.md, identifiers.md, csl-bibliography.md and the
  book's `transcription/conventions.md` (no glyph rule there applies to this entry).
- Pass 1: manifest in `manifest.md`.
- Pass 2: every page read from 300-dpi zooms of each half-column (about six per page), with
  both OCR readings beside them (`pagetext` and `pagetext ... library`); doubtful digits zoomed
  again at 400–600 dpi. Words from the text layer checked against the zooms.
- Pass 3: `./scan validate` is clean, every reference has its target.

## Structure (reviewer, please check)

- `appendix` titled "Bibliography" (p. 115 half-title and p. 117 heading say the same), holding
  the three introductory paragraphs of p. 117, then a `references` division with an empty
  `<title/>` (PreTeXt allows no `introduction` inside `references`, and a `references` with a
  title would print a second heading the page does not have).
- One `biblio type="raw"` per printed work, 350 in all. PreTeXt will number them [1]–[350]; the
  original is unnumbered (a typographic difference).
- The original prints an author's further works indented without the name. They are kept
  without the name, as printed, each with a comment naming the author. Where a column begins
  with a continuing author, the page prints the name again; kept, with a comment.
- Book and thesis titles, and every journal/series title, are `<pubtitle>`; article titles are
  plain text. Judgment calls: a thesis/dissertation title is treated as a book (`pubtitle`);
  Hoppe's "Principien der Flächentheorie" (journal and Leipzig, Koch) is left plain as an article;
  "Gauss's Works", "Ostwald's Klassiker", "Festschrift d. Techn. Hochschule Berlin", "Chicago
  Congr. Papers" are `pubtitle`. "C. R." in the introduction: `pubtitle` covers "Comptes Rendus
  ... des Sciences", with ". Paris." outside.
- Cross-reference entries ("de Salvert, see (de) Salvert.", "van Dorsten, see (van) Dorsten.",
  "von Escherich", "von Lilienthal", "von Mangoldt", "de Tannenberg") and "Notes on Monge's
  Applications, see Monge." are `xref text="custom"` to the first work of the named author.
- Motoda's note cites Knoblauch's paper by title in quotation marks (`<q>`); no xref added.

## Typography choices

- Page ranges: printed mostly with an en dash, some with a short hyphen (e.g. "297-306",
  "133-154", "39-64"); all written `<ndash/>` for one rendering.
- Lincei semester volumes printed with a subscript ("vol. 8₁"): `vol. <m>8_1</m>`.
- Small-capital roman numerals of page counts ("VIII + 541 pp.", "Chaps. X–XIII", "LXXII + 696")
  written as lower-case roman (viii, x–xiii, lxxii); "+" as a plain character.
- Apostrophes are ASCII ' (PreTeXt warns on U+2019).
- The three formulas in titles (Legoux p. 122, Moutard p. 123, Petot and Ricci p. 124) are run
  into the line on the page, so they are inline `<m>`. No displays on any page.

## Digits: method and uncertain readings

In this face the 3 has a flat top and the 8 a round one, but at the scan's resolution they are
nearly identical; Tesseract reads almost every 3 as 8, the library OCR (ABBYY) is right far more
often (it is the one that fits known volume–year pairs, e.g. Ann. ENS ser. 3 vol. 10 = 1893), but
it confuses 5/6 and mis-reads ranges. Method: 5/6, 1/7, 0/9 settled on the 300-dpi zooms; 3/8
taken from the library OCR unless a 400–600-dpi zoom showed otherwise or the reading was
impossible (a range whose first number exceeds its last). Readings a reviewer should check:

- PDF 131, Allé: "9–38" (both OCRs "9–88"; the zoom shows a flat-topped first digit).
- PDF 131, Aoust (right col.): "39–64", "1873" (3/8 not settled by the zoom; library reading).
- PDF 132, Bianchi: "vol. 6₁, 435–438" (library "436"; zoom shows 5). "vol. 3₂", "vol. 4₂",
  "vol. 5₁" subscripts read on zooms; "Torino vol. 30, 748–755" (748 vs 743 unclear).
- PDF 133, Chelini: "483–533" (library 633). Darboux: "1343–1345" (1348 impossible).
- PDF 134, Germain: "1831" (both OCRs "1881"; zoom shows 3; Crelle vol. 7 is 1831).
  Ermakoff "516–580" (library 616, impossible).
- PDF 135, Hadamard "1503–1505" (zoom). Joachimsthal "347–350" (both OCRs 360; zoom shows 5).
  Hansen "vol. 18, 1865; vol. 9, ... 1868" kept as printed.
- PDF 136, Knoblauch: "vol. 103, 25–39" (middle digit unclear; 103 also from Motoda's citation
  on p. 123). Lie: "518–541" (read as 518 on the zoom; 513 possible). Lipschitz "1883, 169–188"
  (zoom shows a flat-topped last digit).
- PDF 140, Zorawski: "vol. 88" kept from both OCRs; may be 33. Zorawski Acta "1892".

## What looks wrong in the original (kept as printed)

With `<!-- As printed: ... -->`:
- PDF 133, Codazzi: "sull uogo" for "sul luogo".
- PDF 135, Guichard: "systémes" (acute) twice, for "systèmes".
- PDF 135, Hansen: no full stop after "Untersuchungen".
- PDF 137, Minding: "gegebone" for "gegebene".
- PDF 137, Moutard: the formula prints 1 over x; Moutard's equation has 1 over z (the glyph
  matches the x of "dx" on a 600-dpi zoom).
- PDF 139, Stuyvaert: no full stop after "surfaces".

Kept without comment (spellings of the page, not clearly misprints): "Instituto" (Banal),
"Richerche", "orthogonali", "cicilici", "Theoria" (Cesàro), "formale" (Reina), "differenzialle",
"allegemeine", "Krümmungsverwandschaft", "Krümmungsmaases" (Ruoss), "Integralrechung"
(Scheffers), "unausdehnbahren", "remarkable", "longeur", "rappresentazzione", "Giornali di Mat."
(Razziboni), "Acta Matematica" (Casorati), "Leipsig" (Hansen), "Fielder", "Math. and Phys."
(Mahler), "ser 1" / "ser 7" without stop, "vol 4" without stop (Beltrami), unaccented French
words ("element", "reductible a", "proprietes", "Determination", "revolution", "algebriques"),
"Mècanique", "spèciale", "infinitesimale". Two entries out of alphabetical order (Genty after
Gilbert, Nannei before Naccari), noted in comments.

## Faint marks (kept at the sensible reading, commented)

- PDF 133, Cayley: a raised dot after "surface", read as the full stop.
- PDF 133, Chelini: a mark over the first e of "linee" (accent-like); kept "linee".
- PDF 136, Lie: a speck before "Archiv".
- PDF 138, Razziboni: damaged u in "Sulla".
- PDF 138, Reina: "super ficie" split at line end with no hyphen (joined); no comma after
  "vol. 6₂" at the line end (kept without).
- PDF 139, de Tannenberg: a second small point after "differentiel.".
- PDF 140, Zorawski: a reader's pen stroke across the k of "Krakau".

## Renumbered divisions

None.

## Conventions to add

- Lincei-style subscript volume numbers: `vol. <m>8_1</m>`.
- Page ranges in the bibliography: `<ndash/>` throughout.
- Small-capital roman page counts: lower-case roman in text ("viii + 541 pp.").
- Bibliography: one raw `biblio` per work; continuation works without the author's name, as
  printed, with an author comment.

## Pages

page 115 (PDF 129) half-title; 116 (PDF 130) blank; list pp. 117–126 (PDF 131–140), each marked
with a page comment. The entry ends at the foot of p. 126.
