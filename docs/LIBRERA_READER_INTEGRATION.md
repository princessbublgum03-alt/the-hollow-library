# Reader improvements inspired by LibreraReader

The Hollow Library is a browser-native, offline-first reader. It already supports EPUB, FB2, MOBI, AZW3, PDF, DOCX, ODT, RTF, HTML, TXT, Markdown and CBZ, with local storage, reading progress, bookmarks, notes, glossary, search, themes, text-to-speech and focus tools.

## Adaptation principles

- Keep the browser-first architecture; do not transplant LibreraReader's Android/NDK build.
- Adapt portable reader concepts: persistent reading position, navigation, typography, search, bookmarks, annotations and offline-first operation.
- Keep EPUB and PDF as specialized renderers while sharing the library and progress model.
- LibreraReader declares GPL-3.0-or-later in its LICENSE.txt. Any future reuse of its source code must comply with those terms, including required notices and source availability for derivative works.
- Review licenses of parser/renderer dependencies independently.

## Implementation roadmap

1. Reliable reading-position restoration for reflowable chapters and paginated EPUB.
2. Consistent chapter/section navigation and quick return to the library.
3. Bookmarks and notes tied to stable book locations, with backup/export support.
4. Reading comfort: typography, themes, spacing, margins, line width and accessible focus controls.
5. Robust format handling with clear parser errors and preservation of imported metadata.
6. Regression tests for offline behavior, persistent positions and navigation.

## References

- LibreraReader: https://github.com/foobnix/LibreraReader
- Main project: https://github.com/princessbublgum03-alt/the-hollow-library
