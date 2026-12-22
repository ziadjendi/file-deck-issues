# Changelog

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
