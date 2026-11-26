# Architecture

```
hyprtk-editor/
├── hyprtk_editor/
│   ├── app.py          QApplication + QML engine + Bridge
│   ├── bridge.py       the single QML-facing facade (slots, signals, palette, tokenising worker)
│   ├── fileio.py       encoding/BOM/EOL detection, atomic writes
│   ├── gitdiff.py      git diff --unified=0 → gutter marks
│   ├── printdoc.py     light-theme print/PDF document
│   ├── highlight.py    Pygments spans + the QSyntaxHighlighter
│   ├── languages.py    detection, curated language list, comment tokens
│   ├── palette.py      bar/pywal palette → colours + syntax roles
│   ├── search.py       pure find/replace + fuzzy ranking
│   ├── textops.py      pure line/selection operations
│   ├── settings.py     JSON preferences
│   ├── session.py      session + draft persistence
│   └── qml/            Main, EditorPane, FindBar, QuickOpen, CommandPalette…
├── bin/hyprtk-edit     launcher (sets the Qt platform theme)
├── install.sh
└── tests/              147 unit tests over the pure layers
```

#### The highlighting constraint (why it is viewport-scoped)

Measured on this stack, with a QML `TextArea`:

| Lines | `QSyntaxHighlighter.rehighlight()` | Plain edit + repaint |
|---|---|---|
| 300 | 21 ms | 2 ms |
| 1,500 | 158 ms | 2 ms |
| 6,000 | 2.4 s | 2 ms |
| 24,000 | 40 s | 8 ms |

Every block formatted by `QSyntaxHighlighter` emits a document change that
QML's text node honours, so a whole-document pass is quadratic. Pygments
tokenises 6,000 lines in 135 ms, so the design is: tokenise once into per-line
spans, then push only the **visible blocks plus the edited block** through
`rehighlightBlock` (0.8–3.4 ms per block). Editing stays at 2–8 ms even in a
24,000-line file. Bulk `QTextLayout.setFormats` is fast but QQuickTextEdit does
not paint formats applied that way, so it is not an option.

#### Palette plumbing

QML singletons cannot read context properties (verified), and PySide6's
singleton registration is unusable in this build, so the palette is exposed as
the notifying `Bridge.palette` property. Its values are converted to real
`QColor` objects in Python: a `QVariantMap` with hex strings reaches QML as
strings, where `color.r` is `undefined` and alpha helper functions silently
produce black.

---

Back to **[Home](Home)** · [repository ↗](https://github.com/hyprtk/hyprtk-editor)
