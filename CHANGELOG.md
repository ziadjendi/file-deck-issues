# Changelog

## 0.5.1

- Settings can now be different for each folder in a window with several folders.
- The library that cleans SVGs has a security fix for crafted CSS.

## 0.5.0

- Check a JSON or MongoDB document against a type, query or mutation of a GraphQL schema: missing and null fields, wrong
  types and enum values are listed with their line.
- Add the missing fields with placeholders, and go from one to the next with Tab. One undo takes them out.
- Mark fields that come from code or are stored as `_id`. The rules are saved with the project.
- The JSON view opens documents copied from the MongoDB shell, with `ObjectId("…")` and `ISODate("…")`.

## 0.4.0

- CSV, TSV and Excel files as a table: find by text or regex, sort, column summary, sheets, formulas, and a list of
  rows that do not look right.
- Color the same values in a column, step through them, show only duplicates, and find duplicate rows.
- Format a column or a row as dates and times, numbers, currencies, UUIDs, text, encoded values, or yes and no. The file
  is never changed.
- Copy as CSV, JSON or Markdown, or save what you see as a new CSV.
- CSV opens as text; press Cmd+Shift+V or Ctrl+Shift+V for the table. To keep Excel files out of File Deck, turn off
  `fileDeck.excel`.

## 0.3.0

- PDFs open in File Deck: all pages in one scroll, small pages and table of contents at the side, zoom, fit, rotate
  and dark pages.
- Find in the whole PDF, with match case and whole words.
- Copy text, or a page as PNG. QR codes on a page: hover to read, click to copy.
- Links show their full address and ask first; scripts in a PDF never run; locked files ask for the password.
- To keep PDFs out of File Deck, turn off `fileDeck.pdf`.
- Needs VS Code 1.90 or newer.

## 0.2.0

- Compare two JSON files by meaning: from the Explorer, or a file with another file, the clipboard or the last
  Git commit.
- Only the differences are shown, side by side or combined; what is equal is folded away.
- Ignore fields by name, path or regex, from a row or typed; ready-made rules for dates and UUIDs. The rules are
  saved with the project.
- List items are matched by id, so one new item is one difference.
- Copy the differences as a Markdown table or JSON Patch.

## 0.1.0

- First release: views for SVG, JSON (with JSONC and JSON Lines) and images.
- SVG: preview, problem list with jump to the line, clean with a before and after view, clean a whole folder,
  copy as SVG, React component, data URI or PNG.
- JSON: tree, table and formatted text; filter by text or regex on keys, values or both; click a key to
  highlight it everywhere; copy paths, values and subtrees.
- Images: zoom, pan, size and transparency.
- QR codes in images and SVGs: hover to read, click to copy.
