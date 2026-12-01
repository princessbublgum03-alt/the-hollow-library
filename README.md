<div align="center">

# THE HOLLOW LIBRARY

<p align="center">
  <img src="public/images/the-hollow-library-cover.webp" alt="The Hollow Library — dark burgundy and brass bookplate" width="100%">
</p>

*A quiet place for deep reading.*

An offline-first, private book library for your browser.

<p>
  <a href="https://princessbublgum03-alt.github.io/the-hollow-library/"><img src="https://img.shields.io/badge/OPEN%20LIBRARY-8D7048?style=for-the-badge&logo=bookstack&logoColor=white" alt="Open The Hollow Library"></a>
  <a href="https://github.com/princessbublgum03-alt/the-hollow-library"><img src="https://img.shields.io/badge/SOURCE-25211D?style=for-the-badge&logo=github&logoColor=E8DDCB" alt="View source"></a>
</p>

<p>
  <a href="https://github.com/princessbublgum03-alt/the-hollow-library/actions/workflows/deploy-pages.yml"><img src="https://img.shields.io/github/actions/workflow/status/princessbublgum03-alt/the-hollow-library/deploy-pages.yml?branch=main&style=flat-square&label=build" alt="Build status"></a>
  <img src="https://img.shields.io/badge/Offline--first-yes-8D7048?style=flat-square" alt="Offline first">
  <img src="https://img.shields.io/badge/Privacy-local%20storage-8D7048?style=flat-square" alt="Local storage">
</p>

</div>

---

## A library that stays yours

The Hollow Library is a browser-based reader built for focused, uninterrupted reading. Your books, notes, bookmarks, and reading progress stay in your browser storage. No account is required.

## Features

- **Your library** — import books, organize your collection, search, sort, and track progress.
- **Wide format support** — EPUB, FB2, MOBI, AZW3, PDF, DOCX, ODT, RTF, HTML, TXT, Markdown, CBZ, and ZIP.
- **A considered reading space** — adjustable typefaces, font size, line spacing, column width, themes, and a warm night filter.
- **Reading tools** — bookmarks, quotes, notes, glossary, chapter summaries, and full-text search.
- **Focus & audio** — focus tools, bionic reading, text-to-speech, RSVP speed reading, and auto-scroll.
- **Offline access** — install it as a PWA and keep reading after the first visit. Previously loaded Google Fonts are cached for offline use.
- **Portable backups** — export and restore your library data as JSON.

## Get started

**Use the app:** [Open The Hollow Library](https://princessbublgum03-alt.github.io/the-hollow-library/)

**Run locally:**

```bash
git clone https://github.com/princessbublgum03-alt/the-hollow-library.git
cd the-hollow-library
npm install
npm run dev
```

Then open the local address printed by the development server.

## Privacy

Books and reading data are stored locally in your browser using IndexedDB. They are not uploaded to an account or library server. Export a JSON backup before clearing browser data or moving to another device.

## Reader architecture and upstream inspirations

The reader is designed as a browser-native, offline-first application. Its format support, navigation, reading comfort, bookmarks, notes, search and accessibility features are implemented against local browser storage and web rendering engines.

A compatibility and implementation roadmap inspired by the feature set of [Librera Reader](https://github.com/foobnix/LibreraReader) is documented in [docs/LIBRERA_READER_INTEGRATION.md](docs/LIBRERA_READER_INTEGRATION.md). This project adapts concepts rather than importing Librera's Android application or native build system. LibreraReader is distributed under GPL-3.0-or-later; any future source-code reuse must comply with those terms and preserve required notices.

## Built with

JavaScript · IndexedDB · Service Workers · epub.js · JSZip · PDF.js

---

<div align="center">

**THE HOLLOW LIBRARY**  
*Read slowly. Keep what matters.*

[App](https://princessbublgum03-alt.github.io/the-hollow-library/) · [Source](https://github.com/princessbublgum03-alt/the-hollow-library) · [Issues](https://github.com/princessbublgum03-alt/the-hollow-library/issues)

</div>
