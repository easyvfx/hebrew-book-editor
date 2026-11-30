# בין האותיות · Between the Letters

A two-page illuminated folio built in **Hebrew Book Editor**, with editable Hebrew typography, an attached word gloss, and two independently shaped text regions around a central alef.

![The two-page folio](showcase-preview.png)

## Open and edit

1. Download [`between-the-letters.book`](between-the-letters.book?raw=true).
2. Open the repository's `index.html` in a current desktop browser.
3. Choose **טען פרויקט** and select the `.book` file. If your browser saves it with a `.json` extension, the editor also accepts that.
4. Click a text box to edit it. The two body-text regions on page 2 use the editor's live split controls. The small gold gloss next to **אוֹר** is editable separately from the word.
5. Save an editable copy with **שמור פרויקט**, or print/export your version.

Frank Ruhl Libre and Heebo are embedded in the project. No font installation, account, API key, or AI service is needed to open this example. Tested with external HTTP/HTTPS requests blocked.

## Downloads

- [Editable native project](between-the-letters.book?raw=true)
- [Two-page A4 PDF](between-the-letters.pdf)
- [Title page](cover.png)
- [Commentary page](commentary.png)
- [Combined preview](showcase-preview.png)

## What makes this example distinctive

- **A live shaped layout:** two overlapping native text-box frames use different split slots and eight boundary bands to leave a diamond-shaped opening in the text.
- **Word-level commentary:** a small two-line gloss is attached to a full-size pointed Hebrew word, using the editor's native `.glossed` structure.
- **Layered typography:** 19 editable text boxes combine large Hebrew display type, niqqud, body commentary, and small captions.
- **A portable project:** fonts, page artwork, text boxes, split geometry, and glosses are saved together in the native `.book` format.
- **Original vector ornaments:** the arch, diamond, and rosettes are SVG artwork, while the letters and body copy remain editable text.

This combination would take substantial manual work in a conventional word processor. It does not claim that professional page-layout software cannot reproduce the result.

## Content and licensing

The title, introductory poem, and commentary were written for this example. The pointed quotation is Genesis 1:3; the small gloss **רֵאשִׁית הַמַּבָּט** is an original interpretive note, not part of the biblical verse. The example is a typographic demonstration, not a scholarly edition.

Original example text, artwork, project layout, and previews are covered by the repository's MIT license. Frank Ruhl Libre and Heebo retain their SIL Open Font License 1.1; their original font bytes are embedded unchanged in the project. Full notices are in [`fonts/OFL-FrankRuhlLibre.txt`](fonts/OFL-FrankRuhlLibre.txt) and [`fonts/OFL-Heebo.txt`](fonts/OFL-Heebo.txt). Font sources: [Frank Ruhl Libre](https://github.com/google/fonts/tree/main/ofl/frankruhllibre), [Heebo](https://github.com/google/fonts/tree/main/ofl/heebo).

## Validation

Created and checked on Windows on 2026-11-30 in installed Chrome. The native project reloads through the editor's actual file input with two pages, 19 text boxes, two shaped split regions, one attached gloss, and both fonts loaded. Editing the heading and gloss, serializing, and reloading preserves the edits and split geometry. No text boxes overflow and no uncaught JavaScript errors occur. Previews were rendered from the actual editor pages; the PDF uses the editor's print layout and was rendered for visual review. This example adds no application code or special stylesheets to the editor.
