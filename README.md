<p align="center"><img src="images/icon.png" width="96" alt="File Deck icon"></p>

# File Deck: CSV, Excel, PDF, SVG, JSON Diff and QR Codes

Opens CSV, Excel, PDF, SVG, JSON and image files in a view that is useful for the file, and lets you act on it: find
duplicates in a table, search a PDF, clean an SVG, filter a large JSON file, compare two of them, check one against a GraphQL schema, read a QR code.
Fast, offline, and no setup.

This repository is the home of the extension: report problems, suggest ideas and ask questions here.
The source code is not public at the moment.

![A JSON file as a tree, with one key highlighted everywhere](images/screenshot-json.png)

## How to open it

- **CSV, SVG and JSON** open the way they did before. Press **Cmd+Shift+V** (Ctrl+Shift+V on Windows and Linux),
  or **Open in File Deck** at the top right of the editor, to switch to File Deck. Press it again to go to the
  text. Cursor keeps this button in the **…** menu.
- **PDFs** open in File Deck directly. To turn this off, set `fileDeck.pdf` to `false`.
- **Excel files** (`.xlsx`, `.xlsm`) open in File Deck directly. To turn this off, set `fileDeck.excel` to `false`. If
  another Excel extension is installed, the editor may open that one first: press **Configure Default** in its
  message, or right-click the file, choose **Open With…**, then **File Deck: Excel**.
- **Images** (PNG, JPG, GIF, WebP, ICO, BMP) open in File Deck directly. The first time, the editor asks which
  image view to use: choose **Keep File Deck: Image**. To keep the built-in preview, turn off `fileDeck.images`.

To open CSV, SVG or JSON in File Deck every time, right-click a file, choose **Open With…**, then **Configure
default editor**.

## CSV and Excel

![A CSV file with the same values in the same color](images/screenshot-table.png)

Works with `.csv`, `.tsv`, `.tab`, `.psv`, `.xlsx` and `.xlsm`. The file itself is never changed.

- **Table** with row numbers, column names that stay in view, and columns you can resize. The separator is found for
  you, and 100,000 rows open at once.
- **Find** by text or regex, in the whole table or one column, and show only the rows that match.
- **Sort** by the real value: numbers as numbers, dates as dates. **Summary** shows what is in a column.
- **Problems** in a CSV, such as a row with too many cells, are listed. Click one to jump to it.
- **Excel**: sheets, dates, percentages and merged cells look as they do in Excel. Select a cell to see its formula.
- **Copy as** CSV, JSON or Markdown, or **Save as new CSV…**. Select cells to copy only those.

**See duplicates.** In the menu of a column, choose **Color same values**: each value that is there more than once
gets its own color. Click one to mark them all and see how often it is there, and step through them with the
arrows. **Show only duplicates** hides the rest, and **Find duplicate rows…** compares whole rows or the columns
you choose.

![Formatting a date column, with a preview](images/screenshot-format.png)

**Format a column or a row.** Choose **Format as…** for dates and times (with a time zone), numbers, currencies, UUIDs,
text, encoded values, or yes and no. The type is suggested and a preview shows the result. A value that does not
fit stays as it is and is marked. If `03/04/2026` could be March or April, you are asked. This changes what you
see and copy, never the file, and it is remembered for each file.

## PDF

![A PDF with small pages at the side](images/screenshot-pdf.png)

- **Read**: scroll through all pages, jump to a page, zoom, fit, rotate. Small pages and the table of contents are
  at the side. Long documents open quickly, because only the pages on screen are drawn.
- **Find** text in the whole document (Cmd+F or Ctrl+F), also when a word is split at the end of a line, and with
  or without accents. **Aa** matches case, **W** finds whole words.
- **Copy** selected text, the text of a page or of the whole document, or a page as PNG at 1x or 2x.
- **QR codes** on a page: hover to read, click to copy.
- **Links** to websites show the full address and ask before anything opens.
- **Locked files** ask for the password in the view. It is not stored.
- **Dark pages** is easier on the eyes at night. The file and copies stay as they are.
- The page and zoom are kept when the window reloads, and the view follows when the file changes.

## SVG

![Cleaning an SVG, before and after side by side](images/screenshot-svg.png)

- **Preview** with zoom and pan on a grid, light or dark background.
- **Clean** makes the file smaller and shows before and after side by side. Nothing changes until you press
  Apply, and undo works as usual. The `viewBox`, ids, title and description are kept.
- **Problems**: broken XML, a missing `viewBox`, scripts, links to other sites, repeated ids and fixed colors.
  Click one to jump to its line.
- **Copy as** SVG, React component (TSX), data URI, or PNG at 1x, 2x or 3x.
- **Clean SVGs in Folder…**, in the folder's right-click menu, lists every file with its saving. Only the ones
  you leave ticked are written.

## JSON

Works with `.json`, `.jsonc`, `.jsonl`, `.ndjson`, `.geojson` and `.webmanifest`, and with documents
copied from the MongoDB shell. Viewing never changes the file.

- **Tree** with item counts, **Table** for lists of objects (click a column to sort), and **Text**, formatted
  and colored.
- **Filter** by plain text or regex, on keys, values or both. The parents of each match stay visible. Enter
  goes to the next match. A regex that takes too long is stopped, so the view never freezes.
- **Click a key** to highlight the same key everywhere and see how often it is there.
- **Copy** the path (`orders[0].status`), the value, or the whole subtree.
- Numbers are shown exactly as written, even ones too long for JavaScript.
- A file with a mistake shows the line and what is wrong, and a button that takes you there.

## Check a document against GraphQL

![A JSON document with its problems listed next to it](images/screenshot-graphql.png)

Answers one question: does this document match a type in my GraphQL schema, and if not, what is missing or wrong?
Useful before you put a document in a database that a query returns later.

1. Press **Check against GraphQL…** in the JSON view, or right-click the file and choose **Check JSON against
   GraphQL…**.
2. Pick the schema, a file or a folder; the nearest is listed first. Then pick the type, or the query or mutation that
   returns it. Types that look like your document come first. Both are remembered for the file.
3. The document **matches**, or each problem is listed with its line: missing or null fields, wrong types, values
   that are not in the enum, at any depth. Click one to go there. It checks again whenever you edit.
4. Press **Add missing fields…** to see what will be added and put it in the file. Tab goes from one value to the
   next, and one undo takes it all out. Values that File Deck filled in, such as `"<UUID>"`, `0` or `false`, stay on the
   list until you change them or press **Keep it**.

It reads JSON, JSON Lines, lists (every item is checked) and MongoDB documents, with `{ "$oid": … }` as well as
`ObjectId("…")` and `ISODate("…")`.

**Fields the document does not have to hold.** Press **Comes from code** for a field that is calculated or loaded
separately, or **Stored as _id**. This is saved in the settings of the project, so a team can share it.

**Types.** `UUID`, `Date`, `DateTime` and `JSON` are known. For your own scalar types, set a regex in
`fileDeck.graphql.scalars`. Fields that are not in the type are hints, not problems.

## Compare two JSON files

![Two JSON files side by side, with only the differences shown and the rules open](images/screenshot-compare.png)

Files are compared by meaning, not by line: spacing and the order of keys never count as a difference.

Start it in one of these ways:

- Select two JSON files in the Explorer, right-click, **Compare JSON in File Deck**.
- Right-click one file, **Compare JSON with…**, or press **Compare…** in the JSON view: another file, the
  clipboard, or the last Git commit.

What you see:

- **Differences only**: what is equal is folded into one line, such as "42 equal fields". Click it to open it.
- **Side by side** or **Combined**. Each difference has a color and a sign: `~` changed, `+` added, `−` removed,
  `↕` moved. In a text, the part that changed is marked.
- The counts at the top filter by kind. **N** and **P** go to the next and previous difference.
- **Copy** all differences as a Markdown table or as JSON Patch.

**Ignore what does not matter.** Select a row and press **Ignore**: only this one, the same field in every list
item, or this name everywhere. Under **Rules** you can also ignore dates and times or generated ids (UUIDs), or
type a rule:

| Rule | Ignores |
| --- | --- |
| `updatedAt`, `*At` | Every field with that name |
| `orders[*].etag` | `etag` in every item of `orders` |
| `**.meta` | `meta` at any depth, with everything in it |
| `/^orders.*Id$/` | Paths that match the regex |

Ignored differences are always counted, and one click shows them. Rules are saved in the settings of the
project, so a team can share them.

**Lists** are matched by `id`, `key` or `name` when each item has its own, so one new item is one difference.
Without one, items are lined up around what stayed the same. You can choose another field, match by position, or
ignore the order. Under **Rules** you can also accept `1` and `"1"`, a missing field and `null`, upper and lower
case, or numbers that are close to each other.

## Images and QR codes

![Hovering over a QR code shows its text](images/screenshot-qr.png)

Zoom, pan, and see the dimensions, file size and whether the image is transparent. **Hover over a QR code** to
read it, **click** to copy it. This works for many codes in one picture, and in SVGs. Links are shown in full
and never opened for you.

## Private and safe

File Deck has no network access and collects nothing. Scripts inside PDF and SVG files and
macros in Excel files never run. It starts only
when you open one of its views or use one of its commands.

## Keys in the PDF view

| Key | Does |
| --- | --- |
| Cmd/Ctrl + F, Enter, Shift + Enter | Find, next match, previous match |
| `+` and `-`, or Cmd/Ctrl + scroll | Zoom |
| `0`, `1` | Fit the width, actual size |
| Left and right arrow, Home, End | Previous and next page, first page, end |
| `R` | Rotate |

## Keys in the picture view

| Key | Does |
| --- | --- |
| `+` and `-`, or Cmd/Ctrl + scroll | Zoom |
| `0`, `1` | Fit in the view, actual size |
| Arrow keys, scroll, or drag | Move |

## Settings

| Setting | Default | What it does |
| --- | --- | --- |
| `fileDeck.images` | `true` | Open images in File Deck instead of the built-in preview. |
| `fileDeck.pdf` | `true` | Open PDFs in File Deck. |
| `fileDeck.excel` | `true` | Open Excel files in File Deck. |
| `fileDeck.qrCodes` | `true` | Look for QR codes in images, SVGs and PDF pages. |
| `fileDeck.background` | `checkered` | Background when a picture opens: `checkered`, `light` or `dark`. |
| `fileDeck.compare.ignore` | `[]` | Fields to ignore when comparing JSON: names, paths or regexes. |
| `fileDeck.compare.ignorePresets` | `[]` | `timestamps` and `ids`: ignore dates and times, or UUIDs. |
| `fileDeck.compare.treatAsEqual` | `[]` | `numberText`, `missingNull`, `letterCase`, `listOrder`. |
| `fileDeck.compare.tolerance` | `0` | Numbers this close to each other count as equal. |
| `fileDeck.graphql.fromCode` | `[]` | Fields that code fills in: `Book.isLate`, or `*.isLate` for every type. |
| `fileDeck.graphql.storedAs` | `{}` | Fields with another name in the document: `{ "*.id": "_id" }`. |
| `fileDeck.graphql.scalars` | `{}` | Regex for your own scalar types: `{ "Locale": "^[a-z]{2}$" }`. |

## Limits

- PDFs are for reading: forms cannot be filled in, and nothing can be signed or changed. A scanned page without
  text cannot be searched.
- Comparing shows differences; it does not merge or edit the files.
- The GraphQL check knows what a schema knows: required, type, enum and list. It does not run queries, and does not
  know lengths, ranges or what your code does to a document.
- Documents in the style of the MongoDB shell cannot be compared, only viewed and checked.
- QR codes only, not barcodes.
- Values cannot be edited in the tree or table.
- Excel: old `.xls` files and workbooks locked with a password cannot be opened. Cell colors, fonts, charts and
  pictures are not shown. A formula shows the result that was saved in the file.
- Changing a currency changes how the amount is written; nothing is converted.
- VS Code and Cursor do not send text files over 50 MB to extensions, so very large JSON and CSV files open as text only.

## Install

- **Cursor**: Extensions panel, search for "File Deck", or see it on
  [Open VSX](https://open-vsx.org/extension/ziadjendi/file-deck).
- **VS Code**: Extensions panel, search for "File Deck", or see it on the
  [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=ziadjendi.file-deck).

See the [changelog](CHANGELOG.md) for what changed in each version.

## Feedback

- **Something wrong?** [Report it](../../issues/new?template=bug_report.yml).
- **Have an idea?** [Suggest it](../../issues/new?template=feature_request.yml).
- **A question?** [Ask in Discussions](../../discussions) or open an issue.

Click **Watch**, then **Custom**, then **Releases** to hear about new versions.

## Licence

Free to use; see [LICENSE](LICENSE). File Deck includes open source libraries, among them
[PDF.js](https://github.com/mozilla/pdf.js), [fflate](https://github.com/101arrowz/fflate),
[GraphQL.js](https://github.com/graphql/graphql-js), [SVGO](https://github.com/svg/svgo) and
[zxing-cpp](https://github.com/zxing-cpp/zxing-cpp); their licences are in `THIRD-PARTY-NOTICES.txt` in the package.
