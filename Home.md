<p align="center"><img src="banner.png" alt="hyprtk-editor — part of the hyprtk suite" width="100%" /></p>

# hyprtk-editor

**Part of the hyprtk suite** · version **0.2.5** · [repository ↗](https://github.com/hyprtk/hyprtk-editor) · [changelog ↗](https://github.com/hyprtk/hyprtk-editor/blob/main/CHANGELOG.md)


A fast, theme-aware text editor for the hyprtk desktop — Qt 6 QML on the
front, Python behind it. Opens like a notepad, grows into the parts of Kate
that earn their keep: real tabs, a session, regex search, 600+ syntaxes, a
command palette, line operations and a minimap.



## Features

**Documents**
- Tabs with per-tab undo history and scroll position, dirty markers and a close guard; drag to reorder, middle-click to close, wheel to cycle
- Session restore (files, caret, scroll, active tab) and autosaved crash-recovery drafts — an unsaved buffer survives a power cut
- Encoding (UTF-8 / UTF-16 LE/BE / ISO-8859-1 / Windows-1252), BOM and LF/CRLF/CR detection, preserved on save
- Atomic saves that keep the file mode; a save refuses to overwrite a file that changed on disk
- External-change detection and *Reload from disk*
- Binary files and very large files open read-only with a banner
- **Git diff gutter** — added, modified and deleted lines against HEAD, in a
  stripe that survives wrap mode and the line-number toggle

**Editing**
- Pygments highlighting for 600+ languages, with a language picker in the palette
- Current-line highlight, bracket matching, line numbers, minimap, word-wrap toggle, zoom
- Duplicate / move / delete line, comment toggle, sort (asc/desc/unique), trim trailing whitespace, join lines, case changes, indent/outdent, tabs ↔ spaces
- Incremental search with case, whole-word and regex modes, match highlighting, previous/next, replace one/all — **per tab**, so each file keeps its own query and replace text
- Quick open (`Ctrl+P`) over open documents, recent files and the current folder, ranked by a fuzzy subsequence score
- **Print and export to PDF** (`Ctrl+K → Print…` / `Export as PDF…`): a separate
  light-theme document, so a dark editor prints as black text on paper with a
  light syntax palette

**Interface**
- Command palette (`Ctrl+K`) over every action — including language, encoding and line endings, so no menu hunting
- Follows the bar's pywal palette; the syntax theme is derived from the same 16 colours, so it matches the wallpaper
- Keyboard-first, with a status bar for line/column, selection, language, encoding, EOL and line count
- Suite integration: open the containing folder in **hyprtk-fm**, open a terminal here, copy the file path
- Drag and drop files onto the window

## Requirements

| | |
|---|---|
| **Python** | 3.10+ |
| **PySide6** | 6.6+ (Qt 6.12 tested) |
| **Pygments** | 2.14+ |

PySide6 and Pygments are already suite dependencies for hyprtk-usb and
hyprtk-iso-creator, so a normal hyprtk install has both. Quickshell is **not**
needed; this is a plain Qt app like the USB/ISO front ends.

## Install

```sh
./install.sh                  # tree in ~/.local/share/hyprtk-editor, launcher in ~/.local/bin
./install.sh --set-default    # also become the default text/plain handler
./install.sh --uninstall
```

Then `hyprtk-edit [FILE ...]`, or launch **Text Editor** from the app menu.
`HYPRTK_DRYRUN=1 ./install.sh` prints what it would do.

## In this wiki

- **[Architecture](Architecture)**
- **[Keyboard](Keyboard)**
- **[Limits](Limits)**

---

Install instructions are in the [repository README ↗](https://github.com/hyprtk/hyprtk-editor#install); the wiki keeps the longer-form notes.
