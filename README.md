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
- **Find / replace:** Ctrl+F (the selected text is searched for), Ctrl+H with a
  replace field — a bar at the top right, like VS Code's: Enter / Shift+Enter
  or F3 / Shift+F3 the next / previous match, Alt+C match case, Alt+W whole
  word, Alt+R regex (POSIX extended, `\1` groups in the replacement), Enter in
  the replace field replaces one, Ctrl+Alt+Enter all (one undo step); Escape
  closes it. Every match is highlighted and kept up to date as you edit.
  From code: `search(text, case_sensitive, whole_word, use_regex)` → the count,
  `matches` (`Found`: `start`, `end`, `groups`), `find_next(backward)`,
  `find_from(pos)`, `replace_next(text)`, `replace_all(text)`, `clear_search()`,
  `open_find(replace)`.
- `font`: a monospaced `window.Font` (default: the built-in 8x16 one);
  `set_theme(syntax.light())`; `tab_size` (4).

Needs Quirk 7.63.0 (regex positions in characters) and `ui` 1.11.0 (`takes_tab`).

## License

MIT
