# Notes: Introduction (printed pp. iii–v, PDF 9–11)

## What was done
- Read the OCR text and the library text of PDF 9–11. Checked them against the page images,
  with zooms of the Latin title blocks, the Commentationes citation, the Monge citation, the
  footnote (PDF 9), the IV, V*a*–V*b* and VI–VII*a* entries (PDF 10), and the signature (PDF 11).
- Wrote `source/entries/introduction.ptx`. `./scan validate`: clean, every reference has its target.
- No displays, figures or macros. One footnote.

## Structure and markup choices (reviewer, please check)
- **Edition list (PDF 9–10).** Each edition is a paragraph that begins with its printed label.
  I*a* and I*b* are a `blockquote` of three `p`, one for each centred title line, because
  PreTeXt has no element for separate lines here. The italic letters of the labels are `<em>`.
  The ids are `introduction-ed-Ia`, `-Ib`, `-II`, `-IIIa`, `-IIIb`, `-IV`, `-Va`, `-Vb`, `-VI`,
  `-VIIa`, `-VIIb`.
- **Citations of the labels** ("I*a*" ×3, "II", "V*a*", "VII") are `xref text="custom"` with
  the printed label. "VII" (PDF 10, "Professor Wangerin, VII") names both VII*a* and VII*b*, and
  it points to VII*a*.
- **Links to other entries.** I made `xref text="custom"` links, keeping the printed words:
  "General Investigations of Curved Surfaces" goes to paper-1827. "abstract" goes to
  abstract-1827. "notes on that paper" and "mentioned in the notes" go to notes-1827. "New
  General Investigations of Curved Surfaces" goes to paper-1825. A reviewer may prefer the
  names left as plain text.
- **pubtitle / articletitle.** `pubtitle`: Bulletin des Sciences Math.; Commentationes …
  classis mathematicæ (one title); Application de l'analyse à la géométrie; Werke (×2);
  Nouvelles Annales de Mathématique; Recherches Générales sur les Surfaces Courbes (V*a*,
  a book); Analytische Geometrie des Raumes; Klassiker der exacten Wissenschaften; Allgemeine
  Flächentheorie (Disquisitiones …); Göttingische gelehrte Anzeigen. `articletitle`: the titles
  that the paper carries inside other publications (II, IV, the two titles in VI). "Gauss's
  Works" (PDF 11, ×2) is left as plain text because it is an English description, not a
  printed title. The Latin title lines of I*a*/I*b* are left plain because they reproduce a
  title page.
- **Signature (PDF 11).** "H. D. Thompson." and the address and date are an `attribution` of
  four `line`s at the end of the `preface`. This validates. The original sets the name flush
  right and the address flush left in small capitals, and the small capitals are left out
  (typography). Because the job lists no authors, no `<author>` was added.
- **Paragraph at the top of PDF 11.** "The second paper …" is set flush left, with no
  indent. I treated it as a new paragraph, because PDF 10 ends with a short line ("are
  mentioned in the notes.").
- "Zusätzen . . . ." (PDF 10, VI) is written as `<ellipsis/>.`, with the space kept before it.
- I joined words broken at line ends: characterizes, useful, originally, recentiores,
  Herausgegeben, Göttingen, Stuttgart. I kept the mid-line hyphens in seventy-three and
  one-fifth.
- "C.–F. Gauss" (PDF 9 II, PDF 10 V*a*) is printed with an en dash: `C.<ndash/>F.`.

## Looks wrong in the original (kept as printed)
- PDF 10, IV: "Par M, Gauss." The page prints a comma after M, confirmed on a zoom, where a
  period is expected. It is kept, with an `<!-- As printed -->` comment.

## Faint marks (not raised as questions)
- PDF 9: a small comma-like mark before "Tom. VI." I read it as a speck and left it out, with
  a comment in the source.
- Stray specks that are not text: PDF 9 "in ˈthat"; PDF 10 "217–258,ˈwithout", "Annales ·de",
  "certaines·classes", "Allgemeine.Flächentheorie"; PDF 11 "Paper of ˈ1825". All ignored.

## OCR corrections checked on the image
- Göttingen (OCR "Géttingen", "Gottingen" on PDF 11 l. 2) is printed with an umlaut. The
  Latin "Gottingensis" and "Gottingæ" have no umlaut, as printed.
- géométrie, théorie générale, élève, l'École, Deuxième Édition, français, d'études, Königlichen,
  Böklen, über, Flächen, Zusätzen, Stück: all read from the image. The OCR read 4 of the 11
  labels wrongly ("Illa", "Vila", "V«", "Hlb"); all were read from the image.

## Unsettled
- None.

## Renumbered divisions
- None.

## Conventions to add
- Edition labels with an italic letter (I*a*, III*b*): roman numeral followed by `<em>` letter.
- A preface's closing signature and address: an `attribution` of `line`s at the end of the preface.
