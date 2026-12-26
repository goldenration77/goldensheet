# SJR's goldensheet

**A private, single-file resume studio inspired by Rutherford's gold foil experiment.**

![Version](https://img.shields.io/badge/version-1.2-d4a017)
![Single file](https://img.shields.io/badge/build-single--file-101828)
![No dependencies](https://img.shields.io/badge/dependencies-none-101828)

[![SJR's goldensheet — four A4 resume templates](screenshots/00-template-gallery.png)](screenshots/00-template-gallery.png)

SJR's goldensheet is a browser-based resume builder. Edit your details on the left, watch the A4 preview update on the right, then export a standalone HTML file or print to PDF. It is one HTML file with no build step, no backend and no account.

## Preview links

All preview images are in [`screenshots/`](screenshots/).

| Editor | Design |
| :---: | :---: |
| [![Editor with the Modern template](screenshots/01-editor-modern.png)](screenshots/01-editor-modern.png) | [![Design tab with four resume templates](screenshots/02-design-templates.png)](screenshots/02-design-templates.png) |
| **Editor — Modern template** · [open](screenshots/01-editor-modern.png) | **Design — four templates** · [open](screenshots/02-design-templates.png) |

| Typeface and fonts | Metro template |
| :---: | :---: |
| [![Typeface panel with a Google Font and an uploaded font](screenshots/03-typeface-fonts.png)](screenshots/03-typeface-fonts.png) | [![Metro template resume page](screenshots/04-metro-resume.png)](screenshots/04-metro-resume.png) |
| **Typeface — Google Fonts and uploads** · [open](screenshots/03-typeface-fonts.png) | **Metro — full A4 page** · [open](screenshots/04-metro-resume.png) |

| About | Credits |
| :---: | :---: |
| [![About dialog](screenshots/05-about.png)](screenshots/05-about.png) | [![Credits dialog](screenshots/06-credits.png)](screenshots/06-credits.png) |
| **About SJR's goldensheet** · [open](screenshots/05-about.png) | **Credits** · [open](screenshots/06-credits.png) |

| Mobile editor | Mobile preview | Mobile design |
| :---: | :---: | :---: |
| [![Mobile editor](screenshots/07-mobile-editor.png)](screenshots/07-mobile-editor.png) | [![Mobile Metro preview](screenshots/08-mobile-preview.png)](screenshots/08-mobile-preview.png) | [![Mobile design tab](screenshots/09-mobile-design.png)](screenshots/09-mobile-design.png) |
| [Editor · open](screenshots/07-mobile-editor.png) | [Preview · open](screenshots/08-mobile-preview.png) | [Design · open](screenshots/09-mobile-design.png) |

## Quick start

1. Download or clone this repository.
2. Open `resume-maker.html` in a modern browser. Double-clicking the file works; no server or build step is needed.
3. Replace the sample content with your own. Changes are saved automatically in the browser.
4. Use **Export HTML** for a standalone file, or **Download PDF** and choose **Save as PDF** in the print dialog.

The app opens with a fictional sample resume, **Ananya Sharma**, so every template is populated immediately. Use **Design → Your data → Clear everything** to start from a blank resume.

## Features

- **Live A4 preview** with a page counter and zoom controls.
- **Four templates:** Classic, Modern, Executive and Metro.
- **Complete editor:** personal details, professional summary, experience, education, skills, projects, certifications and languages.
- **Design controls:** template, accent colour, spacing (Compact / Balanced / Roomy), section order and section visibility.
- **Typeface panel:** built-in fonts, Google Fonts and uploaded font files, with a live sample preview.
- **Autosave:** resume content and design settings stay in the browser.
- **HTML export:** one self-contained file that also prints to A4.
- **PDF export:** uses the browser's print dialog, with A4 page sizing and backgrounds preserved.
- **Responsive:** desktop editor and preview, plus a Content / Design / Preview touch layout on phones.
- **About and Credits dialogs** in the top bar, to the left of **Export HTML**.

## Templates

| Template | Look | Good for |
| --- | --- | --- |
| **Classic** | Serif type, centred header, ruled section headings | Formal, academic and traditional roles |
| **Modern** | Clean sans type, top accent bar, pill-shaped skills | Technology, product and business roles |
| **Executive** | Full-bleed dark header, strong accent rules | Leadership and management roles |
| **Metro** | Navy page, four-colour strip, tile headings, colourful skill chips | Design, creative and portfolio-led roles |

Metro keeps its own tile palette. The chosen accent colour is used in its name area, dates and links.

## Fonts

Open **Design → Typeface** to change the font for the whole resume.

| Source | How to add it | Notes |
| --- | --- | --- |
| **Built-in** | Pick from the Typeface dropdown | System fonts such as Georgia, Palatino, Trebuchet MS, Verdana, Tahoma, Arial, Times New Roman and Courier New |
| **Google Fonts** | Tap a quick chip, or paste a `fonts.google.com/specimen/...` link, a `fonts.googleapis.com/css2` URL, an embed `<link>` tag, or a family name | Requires an internet connection. Google Fonts are linked in the exported HTML. |
| **Uploaded files** | Use **Upload font file** and select `.ttf`, `.otf`, `.woff` or `.woff2` files | Multiple files can be selected, for example Regular and Bold. Uploaded fonts are embedded in HTML exports. |

- Google Fonts are requested only when you add one or reopen a resume that uses one. If a saved Google font cannot load, the resume falls back to a safe font and the Typeface panel shows a warning.
- Uploaded fonts are stored in IndexedDB and registered at the weight and style detected from the font's name table and filename.
- Imported fonts stay in your library when you use **Clear everything** or **Load sample data**.
- Removing a font from the library resets the resume to the template default if that font was selected.

## Export

### HTML

**Export HTML** downloads a single `.html` file named after the resume owner.

- All resume styles are embedded.
- Uploaded fonts are embedded as base64 `@font-face` data, so the file works offline.
- A selected Google Font is included with a Google Fonts stylesheet link.
- The file contains no app interface, scripts or external JavaScript.
- It prints to A4 using the browser's print dialog.

### PDF

**Download PDF** opens the browser's print dialog. Choose **Save as PDF** as the destination. The resume is sized for A4 with zero page margins, and the document title becomes the suggested PDF filename. If your browser offers a **Background graphics** option, keep it enabled for the Metro and Executive templates.

## Privacy and data

- Resume content and design settings are saved in `localStorage` under `folio-resume-v1`.
- Uploaded font files are saved in IndexedDB under `folio-resume-fonts`.
- There is no backend, analytics or account system. Resume content is not uploaded.
- Google Fonts requests go to Google only when you add a Google font or reopen a resume that uses one.
- Clearing browser data removes saved resumes and uploaded fonts.

The storage key names keep the earlier “Folio” prefix so existing resumes continue to load.

## Project structure

```text
.
├── resume-maker.html
├── README.md
└── screenshots/
    ├── 00-template-gallery.png
    ├── 01-editor-modern.png
    ├── 02-design-templates.png
    ├── 03-typeface-fonts.png
    ├── 04-metro-resume.png
    ├── 05-about.png
    ├── 06-credits.png
    ├── 07-mobile-editor.png
    ├── 08-mobile-preview.png
    └── 09-mobile-design.png
```

## Browser support

- Built and checked in Chromium-based browsers; Chrome or Edge is recommended.
- Checked at 320, 360, 390, 414, 768, 900, 901, 1024, 1280 and 1440 px widths.
- Touch navigation, dialogs, font loading, uploads, HTML export and print styles were exercised in Chromium.
- Safari and Firefox, and the operating system's real print dialog, have not been checked.

## Credits and inspiration

- **Concept, name and direction:** SOUMYAJIT ROY (SJR)
- **Design and build:** Sarvam AI
- **Scientific inspiration:** Ernest Rutherford's gold foil experiment (1909–1911), carried out by Hans Geiger and Ernest Marsden at the University of Manchester. Most alpha particles passed through the foil; a small fraction scattered at large angles, leading Rutherford to describe the atom as mostly empty space with a tiny, dense, positively charged nucleus.
- **Metro template:** inspired by Microsoft's Metro design language and the PixelRanger portfolio references at [goldenration77.github.io](https://goldenration77.github.io/newcenter/portfolio-mobile.html).
- **Typefaces:** built-in system fonts, optional Google Fonts, and user-uploaded font files. Fonts remain the property of their respective authors.
- **Sample resume:** “Ananya Sharma” is a fictional persona used only to demonstrate the templates.

The name pairs the gold foil of Rutherford's experiment with the sheet you are writing.

## License

GNU GPL v3
