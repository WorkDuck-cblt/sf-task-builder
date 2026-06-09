# Salesforce Task Builder

A zero-dependency, single-file web app that lets you mock up Salesforce-style task records, share them as self-contained HTML snapshots, and now — bulk-build forms from CSV.

> **One file. No build step. No backend.** Just open `index.html` in any modern browser.

---

## What it does

- **Build mode** — drag-and-drop sections and fields to design a Salesforce-style record layout (16 field types, picklists, multi-select, currency, dates, etc.)
- **Preview mode** — click any field to fill in a value inline
- **Local persistence** — your work auto-saves to `localStorage`
- **HTML export** — download a frozen, shareable snapshot of the form with all values baked in
- **CSV import** — bulk-create field definitions, or populate values, from a spreadsheet
- **CSV templates** — download starter templates that mirror your current form

---

## Quick start

1. Open `index.html` in your browser (double-click the file, or drop it onto a Chrome/Edge/Firefox window)
2. Click **✎ Edit** to enter Build Mode
3. Click **＋ Add Section**, then **＋ Field** to add fields
4. Click **✕ Exit Edit Mode** to switch to Preview, then click any field to enter a value
5. Click **⬇ Export HTML** to download a frozen snapshot to share

---

## CSV import / export

### Importing field definitions (build the form in bulk)

1. In any mode, click **📥 Import CSV** in the top bar
2. Select **🏗 Field Definitions** mode
3. Click **⬇ Download Sample Template** to grab a starter CSV
4. Edit the CSV in Excel / Numbers / Google Sheets
5. Drag the file back onto the import modal (or click to pick)
6. Choose **Append** (add to current form) or **Replace** (start fresh)
7. Click **Apply Import**

**CSV format:**

| section | label | type | default_value | options | link | info |
|---------|-------|------|---------------|---------|------|------|
| Task Information | Subject | text | | | false | false |
| Task Information | Priority | picklist | High | High;Medium;Low | false | false |
| Task Information | Due Date | date | | | false | false |
| Notes | Description | textarea | | | false | true |

- **Required columns:** `section`, `label`, `type`
- **Optional columns:** `default_value`, `options`, `link`, `info`
- **Multi-value cells** (`options`) use `;` or `|` as separator
- **Booleans** accept `true / yes / 1 / y` (case-insensitive)
- **Unknown types** are coerced to `text` with a console warning

**Valid types:** `text`, `textarea`, `richtextarea`, `number`, `currency`, `percent`, `date`, `datetime`, `time`, `email`, `phone`, `url`, `picklist`, `multipicklist`, `checkbox`, `autonumber`

### Importing field values (populate an existing form)

1. Build or import your form first
2. Click **📥 Import CSV** → select **📝 Field Values**
3. Click **⬇ Download Values Template** to get a CSV pre-populated with your field labels as headers
4. Fill in one row of data, save, and re-upload
5. Click **Apply Import** — the first data row populates matching fields

### Exporting

- **📤 CSV Template** (Build Mode bar) — exports your current form as a definitions CSV. Useful for backups or porting to another instance.
- **⬇ Export HTML** (top bar) — exports a self-contained HTML snapshot. The recipient can fill values without needing the original app.

---

## Field types

| Type | Description | Inline-edit input |
|------|-------------|-------------------|
| text | Single-line, ≤255 chars | text input |
| textarea | Multi-line plain text | `<textarea>` |
| richtextarea | Multi-line (UI same as textarea) | `<textarea>` |
| number | Integer or decimal | numeric input |
| currency | Money — formatted with `$` and 2 decimals | numeric input |
| percent | 0-100 | numeric input |
| date | Calendar date | native date picker |
| datetime | Date + time | native datetime-local |
| time | Time only | native time picker |
| email | Validated email | native email input |
| phone | Phone number | tel input |
| url | Web address — auto-prefixes `https://` on display | url input |
| picklist | Single-select dropdown | `<select>` |
| multipicklist | Multi-select (currently single in inline edit) | `<select>` |
| checkbox | Boolean — click cell to toggle | one-click toggle |
| autonumber | System-generated `AUTO-0001` style | read-only |

---

## Data model

State is a single object stored in `localStorage` under `sfTaskBuilder_v1`:

```js
{
  name: "New Task",
  sections: [
    {
      id: "u201",
      title: "Task Information",
      collapsed: false,
      fields: [
        { id: "u202", label: "Subject", type: "text", value: "",
          options: [], link: false, info: false }
      ]
    }
  ]
}
```

The HTML export bakes this JSON between `/*STATE_JSON*/ ... /*END_STATE*/` markers and flips `IS_SNAPSHOT` to `true` so the exported file is view/edit-only (no Build Mode).

---

## Architecture

A single `index.html` file containing:

| Section | Lines (approx) | Responsibility |
|---------|----------------|----------------|
| CSS | 8 → 165 | All styling — CSS variables, components, modal, drag/drop |
| App bar / modals (HTML) | 165 → 310 | Static markup for app bar, build bar, two modals, confirm dialog |
| State + render | 470 → 565 | `state`, `render()`, `renderSection()`, `renderFCell()` |
| Drag & drop | 565 → 595 | Field reorder via HTML5 drag API |
| Inline edit | 595 → 645 | Preview-mode click-to-edit |
| Field modal | 645 → 825 | Add / Edit field configuration |
| CSV import / export | 825 → 1010 | Parser, modal logic, template downloads |
| Toast / utils / init | 1010 → end | UI helpers and entry point |

No build step, no dependencies, no bundler. Edits are made directly to `index.html`.

---

## Known limitations

- **UTF-16 CSVs** — the drop-zone hint mentions UTF-16, but the reader currently decodes UTF-8 only. Use **CSV (UTF-8)** when exporting from Excel.
- **No undo** — `Replace` strategy on import overwrites existing sections. Export an HTML snapshot first if you want a rollback point.
- **No row-count limit** — very large CSVs (10,000+ rows) may briefly freeze the browser during import.
- **No column mapping UI** — CSV column names must match the documented schema exactly (case-insensitive).
- **`multipicklist` inline-edit** currently behaves like a single-select dropdown.
- **`datetime` parsing** uses the browser's native `Date` constructor, which can be locale-sensitive for ambiguous strings.

---

## Browser support

Chrome / Edge / Firefox / Safari (recent versions). The app uses:
- `localStorage`
- `FileReader`, `Blob`, `URL.createObjectURL` (CSV import / export)
- HTML5 drag & drop
- Native `<input type="date|datetime-local|time">`

No transpilation; uses standard ES2017+ syntax.

---

## Project structure

```
sf-task-builder/
├── index.html        # The entire app
└── README.md         # This file
```

That's it. There is no `node_modules`, no `package.json`, no `dist/`. The app is meant to be small, transparent, and forkable.

---

## Roadmap

Reasonable next steps (not yet implemented):

- Column-mapping UI for CSVs whose headers don't match the schema
- Multi-row value import (create N records from N rows)
- A `required` column for definitions, enforced at inline-edit
- Undo / version history snapshots
- True `multipicklist` editing with checkbox list
- JSON export / import alongside CSV

---

## License

No license file in the repo as of this writing. Treat as internal/private until one is added.
