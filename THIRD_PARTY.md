# Third-party components and example material

The main application does not bundle third-party font files as standalone assets. The optional `examples/between-the-letters/between-the-letters.book` project embeds unchanged Frank Ruhl Libre and Heebo font bytes, distributed under the SIL Open Font License 1.1. Their full notices are included in that example's `fonts/` folder.

| Component | How it is used | Upstream |
| --- | --- | --- |
| Frank Ruhl Libre / David Libre | Google Fonts CSS import; SIL Open Font License | https://fonts.google.com/ |
| html-to-image 1.11.11 | Loaded from cdnjs for image-based export; MIT | https://github.com/bubkoo/html-to-image |
| jsPDF 2.5.1 | Loaded from cdnjs for PDF export; MIT | https://github.com/parallax/jsPDF |
| JSZip 3.10.1 | Loaded from cdnjs for Word export; MIT or GPLv3 | https://github.com/Stuk/jszip |

SBL Hebrew and other font names are choices in the UI, not included font downloads. Each font's license governs use, embedding, modification, and redistribution.

`examples/sample-book.pdf` and `docs/images/book-page.png` were supplied by easyvfx for public demonstration. The project license covers the owner's original contributions; it does not relicense third-party fonts or source material appearing in examples. Screenshots show an earlier working session and may differ from the current default interface.
