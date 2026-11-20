# editor

A code editor widget for [Quirk](https://github.com/AlexVachon/quirk)'s `ui`,
written in Quirk: `editor.CodeEditor`.

```quirk
use ui
use editor

app := ui.App("Edit", 900, 600)
ed := editor.CodeEditor()
ed.open("main.qk")                        // its language from the extension
ed.on_change = fn(e) { /* update a title, a status bar */ }
app.root = ed
app.run()
```

- **The text** is an `editor.TextBuffer`: a List of lines, edits that touch only
  the lines they change, undo / redo (typing grouped into words), a `version`
  that `modified()` compares with the saved one.
- **Colours** from the `syntax` package, recomputed only from the edited line on;
  a line-number gutter; the current line highlighted.
- **Keys:** arrows (Ctrl: by word, Shift: select), Home (first non-blank, then
  column 0) / End, Page Up / Down, Ctrl+Home / End; Backspace / Delete (Ctrl: a
  word; Backspace in the indentation: a whole level); Enter keeps the
  indentation and adds one after `{` `(` `[` (between brackets, the closer goes
  on its own line); Tab / Shift+Tab indent and unindent the selected lines;
  Ctrl+/ comments lines in and out; Alt+Up / Down move lines; Ctrl+Shift+K
  deletes the line; Ctrl+A / C / X / V (without a selection, Ctrl+C / X take the
  whole line, and pasting it goes above the cursor's); Ctrl+Z / Ctrl+Y /
  Ctrl+Shift+Z; Ctrl+S (`on_save`, else `save()`).
- **Mouse:** click, Shift+click, drag, double-click a word, triple-click a line;
  the wheel scrolls (Shift: sideways).
- `font`: a monospaced `window.Font` (default: the built-in 8x16 one);
  `set_theme(syntax.light())`; `tab_size` (4).

Needs Quirk 7.60.0 (List.insert / remove_at) and `ui` 1.11.0 (`takes_tab`).

## License

MIT
