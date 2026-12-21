# The Holy Bible: Berean Standard Bible (BSB)

![Source License](https://img.shields.io/badge/original%20text-Public%20Domain-blue)
![Repo License](https://img.shields.io/badge/repository-CC0--1.0-lightgrey)

A clean, searchable Markdown edition of the **Berean Standard Bible (BSB)**, a modern English Bible translation designed to balance accuracy to the Hebrew, Aramaic, and Greek texts with clear, readable language. Originally published in 2022 and officially placed into the public domain on April 30, 2023, this repository provides the complete 66-book Protestant canon (`1,189` chapters, `31,086` verses) complete with pericope headings, parallel-passage cross-references, and `4,853` translation footnotes, organized verse-by-verse in UTF-8 Markdown with Hugo-compatible YAML front matter for reading, study, software integration, and digital publishing.

## Metadata

| Field | Details |
| :--- | :--- |
| **Original Author** | Berean Bible / Bible Hub |
| **Composition Date** | 2022 (dedicated to the Public Domain April 30, 2023) |
| **Original Language** | Modern American English (translated from Hebrew, Aramaic, and Greek) |
| **Edition / Translator** | Berean Standard Bible (2022 text; 2023 public-domain release; Markdown digital edition) |
| **Repository Type** | Primary Text |

## File Structure

The 66 books of the Protestant canon are organized as lowercase hyphenated directories at the repository root (`1,256` Markdown content files excluding `README.md`: `67` `_index.md` files—root plus 66 books—and `1,189` chapter files comprising `1,039` `chapter-<N>.md` files and `150` `psalms/psalm-<N>.md` files):

```text
.
├── .gitattributes
├── CITATION.cff
├── LICENSE
├── README.md
├── _index.md
├── genesis/                     # Old Testament (39 books)
│   ├── _index.md
│   ├── chapter-1.md
│   └── ... (chapter-50.md)
├── ...
├── psalms/                      # 150 Psalms named psalm-<N>.md
│   ├── _index.md
│   ├── psalm-1.md
│   └── ... (psalm-150.md)
├── ...
├── matthew/                     # New Testament (27 books)
│   ├── _index.md
│   ├── chapter-1.md
│   └── ... (chapter-28.md)
├── ...
└── revelation/
    ├── _index.md
    ├── chapter-1.md
    └── ... (chapter-22.md)
```

## Original Sources

* **Primary Source Edition:** Berean Bible, *Berean Standard Bible - BSB (Public Domain)* (2022 text; dedicated to the public domain April 30, 2023), archived at [Internet Archive — `berean-standard-bible_202403`](https://archive.org/details/berean-standard-bible_202403) (cited in lieu of a historical print edition).
* **Digital Facsimile / Upstream Corpus:** [eBible.org — Berean Standard Bible (`engbsb`)](https://ebible.org/details.php?id=engbsb) (combined USFM, VPL/SQL, and plain-text distributions).

## Editorial & Transcription Methodology

* **Digitization Method:** Compiled into structured UTF-8 Markdown from the eBible.org `engbsb` USFM, VPL/SQL, and plain-text distributions.
* **Spelling & Punctuation:** Modern American English orthography (e.g., *honor*, *favor*, *labor*, *armor*, *behavior*, *neighbor*, *center*, *savior*, *scepter*, *judgment*), typographic curly quotation marks and apostrophes (`“`, `”`, `’`), capitalized divine pronouns (`He`, `His`, `You`), and `LORD` (`6,679` occurrences) for the Tetragrammaton.
* **Pagination & Line Numbers:** No print page numbers are used; Scripture is indexed by book directory, chapter file (`chapter-<N>.md` / `psalm-<N>.md`), and verse number.
* **Omissions & Alterations:** Contains the 66-book Protestant canon (`31,086` verses). In line with the critical Greek text used by the BSB, `16` traditional Textus Receptus verses are omitted from the main verse numbering (Matt 17:21, 18:11, 23:14; Mark 7:16, 9:44, 9:46, 11:26, 15:28; Luke 17:36, 23:17; John 5:4; Acts 8:37, 15:34, 24:7, 28:29; Rom 16:24).

## Encoding & Structural Conventions

* **Format:** UTF-8 Markdown (CommonMark / GFM) with Unix (`LF`) line endings and Hugo-compatible YAML front matter (`title`, `linkTitle`, `description`, `weight`, plus `meta`, `year`, `cascade`, `group`, and `listStyle` on `_index.md` files).
* **Reference System:**
  * Each chapter file opens with a level-1 heading (`# <Book> <Chapter>`), followed by optional level-2 (`##`) pericope section headings (`3,060` total), optional level-3 (`###`) subheadings (`59` total, such as the Hebrew acrostic stanza headings in Psalm 119), bold parallel-passage cross-references (`1,324` lines, e.g., `**(Ezekiel 34:11–24; John 10:1–21)**`), and Psalm superscriptions.
  * Verses are placed one per paragraph and prefixed with **bold Unicode superscript verse numbers** (`**¹**`, `**²**`, ...), e.g. from `psalms/psalm-23.md`:

    ```markdown
    # Psalm 23

    ## The LORD Is My Shepherd

    **(Ezekiel 34:11–24; John 10:1–21)**

    A Psalm of David.

    **¹** The LORD is my shepherd;[^2190] I shall not want.

    **²** He makes me lie down in green pastures; He leads me beside quiet waters.
    ```

* **Annotations & Apparatus:**
  * `[^n]` Markdown footnotes appear across `1,091` chapters (`4,853` total footnote references and matching definitions, `0` mismatches) supplying literal renderings, textual notes, and cross-references.
  * No Markdown blockquotes (`>`), italics (`*...*`), editorial square brackets (`[...]`), raw HTML tags, HTML entities, or hyperlinks are used.

## Citation

If you use this repository in research or another project, please cite both the repository and the underlying source edition:

```text
LyteWord. (2026). The Holy Bible: Berean Standard Bible (Digital Edition). GitHub.
https://github.com/lyteword/bsb
```

Machine-readable citation metadata is available in [`CITATION.cff`](./CITATION.cff).

## Licensing & Public Domain Status

* **Original Text:** As stated on the Berean Bible [licensing page](https://berean.bible/licensing.htm):

  > The Berean Bible and Majority Bible texts are officially placed into the public domain as of April 30, 2023. See terms and conditions.
  >
  > Licensing is not required for any use. However, you are welcome to complete the licensing form in order to receive communications as we develop new resources.

* **Repository Contributions:** All formatting, markup, metadata, and editorial work created by LyteWord are dedicated to the public domain under **CC0 1.0 Universal** (see [`LICENSE`](./LICENSE)).

## Contributing & Errata

Spot a typo, OCR artifact, or broken link?
* Open an **Issue** with the file path, line number (or section heading), the incorrect text, and a screenshot or link to the corresponding page in the original source.
