# Limits

- QML's text engine lays out the whole document. Above ~400 KB highlighting and
  the minimap switch off; above 2 MB the file opens read-only.
- The line-number gutter is hidden while word wrap is on — wrapped visual lines
  do not correspond to logical line numbers. The git stripe is a separate
  column for exactly that reason.
- The git gutter marks the working tree against HEAD. A file outside a
  repository, or in a repository git cannot answer for within two seconds, just
  has no marks.
- Printed output has no syntax-error squiggles or search highlights: the print
  document is rebuilt from the plain text, not copied from the live one.
- Highlighting colours only what is on screen; off-screen text is coloured as it
  scrolls in. This is deliberate, and invisible in normal use.
- No LSP, multi-cursor, split view or markdown preview yet — see
  [PLAN.md](https://github.com/hyprtk/hyprtk-editor/blob/main/PLAN.md).

---

Back to **[Home](Home)** · [repository ↗](https://github.com/hyprtk/hyprtk-editor)
