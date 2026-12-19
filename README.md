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
- **Bookmarks:** `toggle_bookmark(line)`, `set_bookmarks(lines)`, `bookmarks`
  (sorted, moved with the lines as you edit), `bookmark_after(backward, wrap)`
  — blue ribbons at the gutter's left edge (the `bookmark` colour).
- **Keys:** arrows (Ctrl: by word, Shift: select), Home (first non-blank, then
  column 0) / End, Page Up / Down, Ctrl+Home / End; Backspace / Delete (Ctrl: a
  word; Backspace in the indentation: a whole level); Enter keeps the
  indentation and adds one after `{` `(` `[` (between brackets, the closer goes
  on its own line); Tab / Shift+Tab indent and unindent the selected lines;
  Ctrl+/ comments lines in and out; Alt+Up / Down move lines; Ctrl+Shift+K
  deletes the line; Ctrl+A / C / X / V (without a selection, Ctrl+C / X take the
  whole line, and pasting it goes above the cursor's); Ctrl+Z / Ctrl+Y /
  Ctrl+Shift+Z; Ctrl+S (`on_save`, else `save()`).
- **Auto-closing** (off until asked, as VS Code's): `auto_close_brackets` —
  `(` `[` `{` typed get their closer after the cursor (before a space, a
  closer or the line's end; not in strings or comments), the closer typed
  again steps over it, Backspace in the empty pair deletes both;
  `auto_close_quotes` — `"` `'` `` ` `` the same (not just after a letter:
  `don't`); `auto_surround` — one typed over a selection puts it inside the pair.
- **Mouse:** click, Shift+click, drag, double-click a word, triple-click a line;
  the wheel scrolls (Shift: sideways).
- **Find / replace:** Ctrl+F (the selected text is searched for), Ctrl+H with a
  replace field — a bar at the top right, like VS Code's: Enter / Shift+Enter
  or F3 / Shift+F3 the next / previous match, Alt+C match case, Alt+W whole
  word, Alt+R regex (POSIX extended, `\1` groups in the replacement), Enter in
  the replace field replaces one, Ctrl+Alt+Enter all (one undo step); Escape
  closes it. Alt+L finds in the selection (the selection made — or the one
  the bar was opened with — tinted, and moved with the text as you edit);
  Alt+P in the replace field preserves case (each match's UPPER, lower or
  Capitalized). Up / Down in a field go through what was searched for /
  replaced with before, in any editor. Every match is highlighted and kept
  up to date as you edit.
  From code: `search(text, case_sensitive, whole_word, use_regex)` → the count,
  `matches` (`Found`: `start`, `end`, `groups`), `find_next(backward)`,
  `find_from(pos)`, `replace_next(text, preserve_case)`,
  `replace_all(text, preserve_case)`, `set_search_scope(a, b)` /
  `clear_search_scope()`, `clear_search()`, `open_find(replace)`. The buffer's
  `anchors` / `left_anchors` are positions moved with every edit (undo too).
- **Multiple cursors:** Alt+click adds a cursor (Alt+click on it takes it
  away), Ctrl+Alt+Up / Down one on the line above / below, Ctrl+D the word
  at the cursor then each next place it is (whole words, as VS Code; any
  text you selected yourself), Ctrl+Shift+L all of them; Escape or a click
  goes back to one. Typing, Backspace / Delete, Enter, Tab, the arrows,
  Home / End (with Shift: selecting) happen at every cursor — one undo
  step (typing a word: one, as with one cursor), and undo / redo put every
  cursor and its selection back; Ctrl+C / X copy a line per cursor and
  Ctrl+V gives one back to each when the counts match. Ctrl+U takes back
  the last cursor added (a Ctrl+D too far). A box: Shift+Alt+drag, or
  Ctrl+Shift+Alt+arrows — a cursor on each line, the same visual columns
  (lines too short left out). From code: `add_cursor(pos, select_to)`,
  `add_cursor_vertical(by)`, `select_next_occurrence()`,
  `select_all_occurrences()`, `select_box(a_line, a_vcol, b_line, b_vcol)`, `column_select(direction)`,
  `cursor_undo()`, `selections()` (`Sel`), `cursor_count()`,
  `clear_cursors()`. A `TextBuffer` keeps its `snapshot()`'s cursors with
  each undo step (`restored` after undo / redo).
- **Marks** (diagnostics): `set_marks([editor.Mark(line, col, message,
  level="error", end_col=-1)])` draws a wavy line under the word at `col`
  (red errors, yellow warnings, blue info), the message as the tooltip;
  `next_mark(backward)` goes to the next one (F8), `mark_at(pos)`. Lines
  added or taken out above a mark move it. A line with an error or a
  warning has its number in that colour (`mark_line_numbers`, on;
  `marked_lines()`: line -> the worse level).
- **Hover card** (as VS Code's): `on_hover(editor, at)` is called when the
  mouse comes onto a word (`at`: the `Pos` where it starts; once per word);
  answer with `show_hover(at, markdown)`, now or later (false if the mouse
  has left the word). Once the mouse has rested `hover_delay` ms (500) on
  the word, or on a mark, a card shows over the text: the mark's message
  (a square of its colour in front), then the markdown — code blocks in
  the file's colours and font, `---` a rule, the docs wrapped with `code`,
  **bold** and links. The wheel over it scrolls it; the mouse can move onto
  it; a key, a click elsewhere, the wheel outside it or another word close
  it; an edit forgets what was said. `hover_wait()` (ms until it shows),
  `hide_hover()`, `word_at(px, py)`; `markdown_blocks` / `inline_pieces` /
  `card_rows` lay it out.
- **Ctrl+click** (Cmd on macOS): `on_ctrl_click(editor, at)` when a word is
  Ctrl+clicked, the cursor moved there first (go to its definition). While
  Ctrl is held the word under the mouse is underlined and the pointer is a
  hand; elsewhere over the text it's the I-beam (ui 1.21.0 `pointer_at`).
- **Completion** (as VS Code's suggestions): `on_complete(editor, at,
  trigger)` asks for the word starting at `at` — when a name is being typed,
  after one of `completion_triggers` (".": `trigger` is that character) or
  on Ctrl+Space; answer with `show_completions(at, items)` of
  `editor.CompletionItem(label, kind, detail, insert, start, filter)`, now
  or later. Typing filters them (the letters in order, a name starting with
  them first, the matched letters highlighted); Up / Down / Page Up / Down
  or the wheel pick, Enter / Tab or a click inserts (one undo step), Escape,
  a space or moving away closes. `completing()`, `completions()`,
  `completion()`, `accept_completion()`, `close_completions()`;
  `match_score` / `filter_items` do the matching.
  `on_complete_item(editor, item)` when one is picked: answer with
  `show_completion_doc(item, markdown)` and a panel beside the list shows
  its `detail` (as code, in the file's colours) and that documentation.
- `apply_edits([[start line, start col, end line, end col, new text], ...])`
  replaces ranges (a rename's) as one undo step, the cursor kept in place.
- `font`: a monospaced `window.Font` (default: the built-in 8x16 one);
  `set_theme(syntax.light())`; `tab_size` (4).

Needs Quirk 7.64.0 (regex positions in characters; `ui` 1.14.0 `tooltip_at`).

## License

MIT
