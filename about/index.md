---
layout: default
title: "About the translations"
description: "How the translations are made and checked, what reading grade, citation grade and full citation grade mean, and what the measurements show."
seo:
  type: WebPage
permalink: /about/
---

# About the translations

The translations are made with an automated, AI-assisted pipeline that takes each book through several stages, from the page images to a collated English text. The translator's [translation-pipeline](https://github.com/sweisman/translation-pipeline) repo describes it in detail.

They are prepublication texts: complete, and close to ready for print, with the diagrams and illustrations still to come. Each work's page says whether this is the first English translation of the book, or the first complete one, and links a companion PDF of editorial footnotes.

## Three grades

Every work is published at one of three grades. A grade records how thoroughly the translation has been checked against its source, not how it was produced.

**Reading grade.** A complete, readable translation, made from the page images. Selected passages have been checked independently for invented or unsupported text. It is suitable for reading and research; check the original before quoting a number, a name or an exact phrase.

**Citation grade.** Every clause of the translation has been compared with a line-by-line transcription of the original. In a sample of the book, numbers, names and doubtful letters have also been read again from the page by an independent reader, and every difference settled on the page. It is suitable for quotation with a page reference.

**Full citation grade.** Everything in citation grade, and the whole book has been transcribed a second time by independent readers who had not seen the first transcription or the translation. The two transcriptions were compared throughout, figures and numbers included, and every difference of substance was settled on the page.

At every grade, what the page leaves in doubt is marked, not guessed. No grade is a promise that no error remains, and none means that a human scholar has reviewed every line. Where a point is critical, consult the original, which is linked from every work's page.

Of the 76 works here, four are full citation grade: the Vilna Gaon's *Ayil Meshulash*, Gemma Frisius's *Libellus de locorum describendorum ratione*, the anonymous *Mishnat HaMiddot* and Isaac ibn al-Aḥdab's *Orah Selulah*. Twenty-three are citation grade, and each is marked in [the corpus](/works/). The rest are reading grade and are offered as nothing more.

Eight of the citation-grade works were checked before the present method was settled, in a different way: each was read complete against its source, and a sample of whole pages was transcribed again independently and compared with the translation. They are the Maharal's *Be'er HaGolah*, David Gans's *Nechmad VeNa'im*, Riccioli's *Astronomia Reformata*, R. Chaim Vital's *Sefer HaTechunah*, Tycho Brahe's *Astronomiae Instauratae Progymnasmata* and *De Mundi Aetherei Recentioribus Phaenomenis*, Scheiner's *Rosa Ursina sive Sol* and Longomontanus's *Astronomia Danica*. The front matter of every PDF states which checks it received.

Eleven of the reading-grade works have had part of the stricter check, and their PDFs open with a note headed "This edition has been checked at citation grade." A stratified sample of each was re-read from the page by readers who had not seen the translation, and every disagreement in what a citing reader depends on -- figures, names, headings, whether a passage is there at all -- was settled before publication. As the note says, that is a claim about a sample. Without the clause-by-clause comparison of the whole book, they are listed here as reading grade.

Grade matters because errors in machine-assisted translation do not show in the finished prose. A misread word can still yield fluent English, and a wrong reading reads as naturally as a right one. Fluency says little about reliability. What matters is how the translation was checked.

## How the quality is measured

Skepticism about machine translation of historical books is reasonable. The answer is measurement, not assurance.

The checks are adversarial. An independent reader works from the page images without seeing the translation, decides what the source says, and only then compares that reading with the published text. Each substantive difference is examined against the printed page, and consequential disagreements get a third check.

That third check matters. Roughly one criticism in six has failed to survive it. Errors run in both directions: in one instructive case the translation was right and the criticism wrong, which became clear only when the page was examined again at high magnification.

The checking has to be checked too.

## What the measurements show

Even reading grade is a solid text. Sampled checks of reading-grade work have found:

| Material | Defects per 1,000 words |
| --- | --- |
| Latin printed prose, institutional greyscale scans | about 1 |
| Hebrew printed prose, one-bit thresholded scans | about 10 |

Most of the difference between those figures comes from the scans, not the languages. A greyscale scan keeps a faint impression; a one-bit scan can erase it. Once the image has lost a letter, no later step can recover it. The Hebrew figure is a floor set by the digitization, not a verdict on Hebrew.

The first two full-citation-grade books show what the first transcription is worth when every page is read a second time. In the short Latin book, printed in clear roman type, the second reading found no misread word or number. In *Ayil Meshulash*, a Hebrew book of 59,000 words printed in worn type, the second reading and a comparison with a second copy of the same printing found and corrected 68 misread words, letters or numbers: about one in every 900 words. In Hebrew type many letters look alike, and a worn letter easily passes for another, so these checks matter more there than they do for clear Latin print.

Comparing every clause of the English with the transcription, as citation grade requires, finds something to correct in one to three clauses in a hundred. Most are small words dropped, such as "now" or "and"; in the Latin book, none came from misreading the page.

Where the source is clean and regular, the results are better still. Five sets of Clavius's numerical tables were checked exhaustively -- about nine thousand numerals -- with essentially no transcription errors, and the few apparent exceptions were places where the translation had correctly repaired the printer's mistakes. Hebrew numerals and *gematria*, numbers written as letters in running prose, have proved less of a problem than expected: across the most date-dense passages examined, the numerical readings, Hebrew-calendar years included, have been highly reliable.

One book was tested further than any other. It was translated twice, independently, from two different digitizations, with neither translation seeing the other, and the two English texts were collated across about two hundred thousand words. The comparison found several hundred genuine disagreements that had survived both translations' own review. It also showed the limit of the method: the two translations are wrong together in roughly a sixth of cases, and no amount of comparison finds those. Independent translations can find many errors, but they cannot replace the page.

These rates come from particular books. They are not offered as rates for other books, typefaces or manuscripts.

## Where it fails

Testing has shown several limits that matter to anyone using these editions.

**The machine's own confidence is a poor guide.** The translations mark passages where the system was uncertain, but the marks track linguistic difficulty rather than actual error. Across the worst-marked passages examined, most marks sat on text that was legible and merely hedged, while the worst passage found anywhere carried almost no marks. The `[?]` marks are not a map of where the errors are.

**A sample finds defects; it does not prove the rest clean.** One damaged run of tables was checked twice, first by sampling and then cell by cell, and the full check found several times as many defects, including corrupted material in a block the sample never reached. In *Ayil Meshulash* the sample showed less than half the error rate the full second reading found. A clean sample means only that what was sampled was clean.

**A second reading of the same worn copy can do harm.** Where the type is worn, a second reader can "correct" a reading the first had right. In *Ayil Meshulash* a second copy of the same printing settled such places, and showed that a number of apparent printer's errors were only worn letters: the second copy prints them correctly.

**Arithmetic cannot verify the text.** Astronomical tables are regular, which makes automatic consistency checks tempting. That regularity is the danger: when a value is unreadable, a system may supply the value the pattern predicts, and the invented reading then fits the table better than the number actually printed. Automatic checks were tried for this purpose and discarded.

In the end, the page itself has to be read.

## What is possible

The first work carried the whole way was the Maharal's *Be'er HaGolah*. It was collated clause by clause against the Hebrew: 5,711 sentences, the whole book rather than a sample.

That pass found 38 defects, four of which changed the meaning. All were fixed. About 1,150 citations were checked against the verses themselves rather than their labels, and none was wrong. Several hundred enumerations -- a fourteen-member derashah, a seven-tradent sugya, the seven Noahide commandments -- were counted in Hebrew against English, and every one was complete. The only text dropped anywhere in the book was at word scale: two words and one relative clause. Where the copy-text departs from the Masoretic text or the received Gemara, the translation follows the copy-text, consistently.

The four meaning-changing defects are the argument for reading everything rather than sampling, because they share no signature. One inverted a polarity, one swapped a speaker, one dropped a word, and one presented a struck sentence as an editorial supplement. There was no pattern to extrapolate from. Three of the four contradicted the translation's own rendering of a parallel phrase a few lines away: the text disagreed with itself where nothing marked a difficulty.

That book was translated from a fully digitized Hebrew text rather than from page images, so none of its defects began as a misread scan. It measures something different from the table above: what survives translation when the source text is not in doubt.

The result, at citation grade and above, is a text whose remaining uncertainties are written down rather than assumed absent. Twenty-seven works have now reached that standard. The pipeline makes the first English text cheap enough that the final check is the affordable part.

## Fidelity and readability

The goal is fluent, modern English that an educated reader can follow without reaching for the Latin or Hebrew at every line.

The syntax of the original is not reproduced mechanically. A long Latin period whose main verb arrives only after several nested clauses may become two or three English sentences. The structure changes where it must; the argument does not.

Nothing is intentionally omitted, summarized or invented. Negations, numbers, technical terms, distinctions, examples and analogies are kept. Readability matters, but never more than what the source says.

## Technical vocabulary

Technical vocabulary is translated consistently and, where it helps, tied to its modern equivalent.

A significant Latin or Hebrew term of art may be glossed where it first appears, with the original beside the English, and then rendered the same way throughout. Historical names, star names and specialized vocabulary are identified where that helps the reader.

Tycho's "Lucida Vulturis volantis," for example, is identified as Altair in Aquila, and Gersonides' medieval Hebrew astronomical terms are related to the corresponding concepts of the Ptolemaic system.

## Mathematical and astronomical content

Mathematical and astronomical material -- sexagesimal values, spherical-triangle calculations, calendar arithmetic, tables -- is treated as part of the text, not as an appendix to it.

Tables are reproduced cell by cell and degree by degree. Apparent compositor's errors in the original are corrected openly with `[recte: ...]` notation, never silently.

Where damaged ink, worn type or an ambiguous letter prevents a secure reading, the best reading is kept and marked `[?]`, and a bracketed pair marks a genuine ambiguity the page cannot decide. These marks record doubt about the source. They are an invitation to consult the original, not a guide to where translation errors are likely.

## Illustrations and diagrams

The PDFs are currently text-only.

Geometric figures, instrument schematics, concentric-sphere charts and other diagrams from the source works are extracted and represented by structured descriptions of the labels, arcs, points and geometric relationships visible in the original woodcut or engraving.

Tycho's _De Mundi Aetherei_, for example, contains 93 such figures, from constructions in spherical astronomy to diagrams of the comet's proposed orbit within the solar sphere.

For inquiries about a high-quality illustrated print edition of any of these works, please get in touch using the contact details on the front page.

## The translator

Ars Astronomica is the work of Scott Weisman, a senior backend engineer whose career has been in distributed systems, data pipelines, cloud infrastructure and applied AI. It grew out of his interest in the history of astronomy and cosmology. The first book translated was David Gans's [*Nechmad VeNa'im*](/works/david-gans-nechmad-venaim/), a Hebrew astronomy by a man who had worked beside Tycho Brahe and Kepler. Wanting to read it in full, and finding no English translation, he built a translation pipeline to make one.

That pipeline now carries a book from the page scans to a finished English edition: transcription, translation in batches checked against one another for consistency, and the measured quality review described above. The translations are made with the assistance of Claude and ChatGPT. [Tychonides](https://tychonides.com), a database of historical astronomical observations, is a direct offshoot of this project.

[GitHub](https://github.com/sweisman)
