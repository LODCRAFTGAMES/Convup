![ConvUp](02-unir-pdf.png)
# ConvUp

Browser-only file converter. PDF, images and audio are processed on your own
device: there is no upload endpoint, no account and no watermark.

**Live site: https://convup.lodcrafttools.workers.dev**

## Why

Every "free" converter asks you to upload the file first. For a contract, a
bank statement or a medical report, that is the whole problem: you are handing
a document to a server you know nothing about and hoping it gets deleted.

ConvUp does the work in the tab with `pdf-lib`, `pdf.js`, `Tesseract.js`,
`JSZip` and a Web Worker. The only network requests are the app's own static
files and, for OCR, the language model. Your document never appears in any
request — open the Network tab and convert a file to check it.

## Tools

| Tool | What it does |
|---|---|
| [Merge PDF](https://convup.lodcrafttools.workers.dev/herramientas/unir-pdf.html) | Join several PDFs, reorder them, export one file |
| [Split PDF](https://convup.lodcrafttools.workers.dev/herramientas/dividir-pdf.html) | Extract pages or ranges into separate files |
| [Compress PDF](https://convup.lodcrafttools.workers.dev/herramientas/comprimir-pdf.html) | Reduce size, with a before/after report |
| [Rotate PDF](https://convup.lodcrafttools.workers.dev/herramientas/rotar-pdf.html) | Turn pages 90°, 180° or 270° |
| [Add page numbers](https://convup.lodcrafttools.workers.dev/herramientas/numerar-paginas-pdf.html) | Number pages with position, format and start value |
| [PDF to JPG](https://convup.lodcrafttools.workers.dev/herramientas/pdf-a-jpg.html) | Render pages to images |
| [JPG to PDF](https://convup.lodcrafttools.workers.dev/herramientas/jpg-a-pdf.html) | Build a PDF from photos |
| [PDF to Word](https://convup.lodcrafttools.workers.dev/herramientas/pdf-a-word.html) | Editable `.docx` from the text layer |
| [Word to PDF](https://convup.lodcrafttools.workers.dev/herramientas/word-a-pdf.html) | `.docx` to PDF |
| [PDF to Excel](https://convup.lodcrafttools.workers.dev/herramientas/pdf-a-excel.html) | Tables to a real `.xlsx` with separated columns |
| [PDF tables to CSV](https://convup.lodcrafttools.workers.dev/herramientas/tablas-pdf-a-csv.html) | Same extraction, plain text |
| [OCR PDF](https://convup.lodcrafttools.workers.dev/herramientas/ocr-pdf.html) | Local OCR, adds a selectable text layer |
| [Remove PDF metadata](https://convup.lodcrafttools.workers.dev/herramientas/eliminar-metadatos-pdf.html) | Strip author, software, XMP and attachments |
| [Convert audio](https://convup.lodcrafttools.workers.dev/herramientas/convertir-audio.html) | MP3/WAV with a local Web Worker |

English version: <https://convup.lodcrafttools.workers.dev/en/>

## Known limits

- Scanned PDFs have no text layer. They need OCR before PDF to Word or Excel.
- Multi-column PDF-to-Word output may need manual fixes: a PDF stores text
  fragments at coordinates, not paragraphs, so reading order is a guess.
- Audio is capped at 15 minutes and 200 MB per file. Everything runs in the
  tab, and the tab has limited memory.
- Tables drawn as images cannot be extracted without OCR first.

## Stack

`pdf-lib`, `pdf.js`, `Tesseract.js`, `JSZip`, LameJS, Web Audio, Tailwind CSS.
Everything is served from the same origin; no external CDNs at runtime except
the OCR language model.

## Privacy and ads

The site is free and ad-supported. Ads load when you open a tool; in the EU,
the UK and Switzerland only after you consent. No pop-ups on the homepage, no
forced clicks, no "wait 30 seconds to download": the file is generated before
any ad gate.

Read the full policy: <https://convup.lodcrafttools.workers.dev/privacidad.html>

## License

MIT. See [LICENSE](LICENSE).
