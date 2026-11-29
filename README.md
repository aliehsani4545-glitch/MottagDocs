# MottagDocs — Offline Document Toolkit in a Single HTML File

> **Status: independent prototype.** A personal project. It is not an official
> or approved tool of any organisation, including any municipality. It is
> designed with privacy in mind but has not been security-reviewed or
> approved for use with confidential data.

MottagDocs is a self-contained web page for everyday document tasks. It runs
**entirely in the browser, with no network access**. Every library is
embedded in the HTML file, and a Content-Security-Policy (`connect-src 'self'`)
stops the page from sending data elsewhere. The user interface is in Swedish.

## Problem

Caseworkers often need small document operations, such as merging intake
documents, turning a photo into a PDF or converting a Word file. The common
online tools upload files to third-party servers, which is unacceptable for
confidential information. MottagDocs does the same tasks locally and works on
a machine with no internet connection.

## Features

| Tool | Description |
|---|---|
| Sammanfoga PDF | Merge several PDFs |
| Bild till PDF | Convert images to a PDF |
| Redigera PDF | Add text annotations and edit pages |
| Word till PDF | Convert `.docx` to PDF (selectable text or image-based) |
| PDF till Word | Extract text, bold/italic and approximate headings into `.docx` |
| Extrahera text | Extract plain text from a PDF |

The built-in "Om" (About) page states the tool's limits openly. For
example, drawing a box over text **is not true redaction**, because the
underlying text can still be copied.

## Screenshots

| Desktop | Phone (375 px) |
|---|---|
| ![MottagDocs on desktop](docs/screenshots/desktop.png) | ![Merge tool on a phone](docs/screenshots/mobile.jpg) |

## Accessibility

- All file pickers can be opened with the keyboard (Tab, then Enter or Space).
- Files in the merge list can be reordered with arrow buttons as well as by dragging.
- Text meets WCAG AA contrast, focus is always visible, and animations are
  turned off when the system asks for reduced motion.

## Technology

Vanilla HTML/CSS/JavaScript with these libraries embedded locally:
pdf-lib (MIT), jsPDF (MIT), PDF.js (Apache-2.0), docx-preview (Apache-2.0),
html2canvas (MIT), JSZip (MIT).

## Usage

Download `index.html` and open it in a modern browser (Chrome, Edge or
Firefox). No installation or server is needed.

## Project structure

```
index.html   Complete application (about 3.2 MB, libraries inlined)
README.md
```

## Known limitations

- The repository holds only the **built** single file. The un-bundled
  source and the build step are not version-controlled, which makes changes
  hard to review.
- There are no automated tests.
- No true redaction, and PDF→Word does not keep the exact layout.
- Large PDFs are limited by the browser's available memory.

## Future improvements

- Commit the source files and a reproducible build script.
- Add tests for each document operation.
- Merge with [safedocs-portal](https://github.com/aliehsani4545-glitch/safedocs-portal),
  which explores the same idea.

## Author

**Ali Ahsani**: [LinkedIn](https://www.linkedin.com/in/ali-ahsani-646634230) · [GitHub](https://github.com/aliehsani4545-glitch)
