# Reader improvements inspired by LibreraReader

This document records the compatible reader capabilities planned for The Hollow Library.

## Existing foundation

The Hollow Library is an offline-first browser application built around IndexedDB, a service worker, epub.js, PDF.js and local file imports. It already supports EPUB, FB2, MOBI, AZW3, PDF, DOCX, ODT, RTF, HTML, TXT, Markdown and CBZ, plus bookmarks, notes, glossary, full-text search, text-to-speech, RSVP, themes and reading progress.

## Adaptation principles

- Keep the browser-first architecture; do not transplant LibreraReader's Android/NDK build.
- Prefer portable, web-native reader behaviors: persistent reading position, navigation, typography, search, bookmarks, annotations and offline-first operation.
- Treat PDF and EPUB as specialized renderers while keeping the library and progress model consistent.
- Do not copy GPL-licensed source files or native dependencies into this repository as part of this design note. LibreraReader declares GPL-3.0-or-later in `LICENSE.txt`; any future code reuse must retain notices and comply with the applicable GPL terms, including source availability for derivative works.
- Review third-party parser/renderer licenses independently before adding or bundling dependencies.

## Suggested implementation sequence

1. Improve reading continuity: restore the last saved location reliably for both reflowable chapters and paginated EPUB.
2. Strengthen the reader's navigation layer: chapter/section outline, previous/next navigation, and quick return to the library.
3. Improve annotations: bookmarks and notes associated with a stable book location, with export/import support.
4. Improve reading comfort: typography, themes, spacing, margins, line width and accessible focus controls.
5. Improve robust format handling: surface parser errors and unsupported-format conditions without losing imported metadata.
6. Verify offline behavior and add regression tests around persistent positions and navigation.

## Source project

- LibreraReader: https://github.com/foobnix/LibreraReader
- License: GPL-3.0-or-later
- Main project: https://github.com/princessbublgum03-alt/the-hollow-library
