<div align="center">

# 🧩 AG Grid for Wappler

**A powerful, no-code data grid for [Wappler](https://wappler.io) App Connect, built on AG Grid v35.**
Sort, filter, edit, group, export and import, all configured from the Wappler UI.

[![npm](https://img.shields.io/npm/v/@cdmx/wappler_ag_grid?logo=npm&logoColor=white&label=npm&color=cb3837)](https://www.npmjs.com/package/@cdmx/wappler_ag_grid)
[![AG Grid](https://img.shields.io/badge/AG%20Grid-v35.1-2563eb?logo=javascript&logoColor=white)](https://www.ag-grid.com)
[![Wappler](https://img.shields.io/badge/Wappler-extension-ff6b35)](https://wappler.io)
[![CSP ready](https://img.shields.io/badge/CSP-ready-16a34a?logo=letsencrypt&logoColor=white)](#-content-security-policy)
[![License: MIT](https://img.shields.io/badge/license-MIT-22c55e)](#-license--support)

[🌐 Website](https://cdmx.in) · [📦 npm](https://www.npmjs.com/package/@cdmx/wappler_ag_grid) · [📝 Changelog](CHANGELOG.md) · [🐞 Report an issue](https://github.com/cdmx-in/wappler_ac_ag_grid/issues)

</div>

---

## ✨ Features

| | |
|---|---|
| 🔎 **Sort, filter, paginate** | Floating filters, quick filter, preset filters and sort orders |
| ✏️ **Inline editing** | Cells, rows, dropdown selectors, batch and bulk editing |
| 📤 **Export / 📥 Import** | CSV, PDF and Excel export, CSV and XLSX import |
| 🎨 **Themes & styling** | Alpine, Balham, Material, Quartz or your own, plus dark mode and RTL |
| 💬 **Rich tooltips** | Plain text or full HTML from your own JavaScript functions |
| 🎛️ **Action buttons** | Edit, View, Delete and up to 20 custom buttons per row, with conditions |
| 🧱 **Groups & totals** | Column groups, count and sum footer, tree data |
| 💾 **Saved layouts** | Remember column order and visibility in the browser |
| 🔒 **CSP friendly** | Works without `'unsafe-inline'` for scripts and styles |
| 🌍 **Locales** | English, Russian, Hebrew and Portuguese |

---

## 📦 Install

Search for **`@cdmx/wappler_ag_grid`** in Wappler's extension manager and install it. The package is on [npm](https://www.npmjs.com/package/@cdmx/wappler_ag_grid) and tagged `wappler-extension`, which is how Wappler finds it.

> [!NOTE]
> Upgrading is simple: update the module in your Wappler project and the files are overwritten. v35 is **non-breaking** for existing grids (see [Upgrade notes](#-upgrade-notes)).

## 🚀 Quick start

1. Add a **Server Connect** data source (for example `sc_employees`).
2. Insert the **AG Grid** component and set its **ID** and **Data Source**.
3. Pick a theme and switch on the options you need.

```html
<dmx-ag-grid
  id="grid1"
  dmx-bind:data="sc_employees.data.employees"
  grid_theme="ag-theme-alpine"
  pagination="true"
  sortable="true"
  filter="true"
  floating_filter="true">
</dmx-ag-grid>
```

---

## 🧭 What's in this README

| | Section | |
|---|---|---|
| 🔧 | [Properties and options](#-properties-and-options) | every setting with its default |
| 📚 | [Feature guides](#-feature-guides) | styling, tooltips, editing, actions, and more |
| ⚡ | [Action attributes](#-action-attributes) | Load, Export, Filters, Column state, ... |
| 💡 | [Examples](#-examples) | copy-paste snippets |
| 🔒 | [Content Security Policy](#-content-security-policy) | run under a strict CSP |
| 🆕 | [What's new](#-whats-new) | recent releases |
| 🔄 | [Upgrade notes](#-upgrade-notes) | v34 → v35 |
| 🧪 | [Tests](#-tests) | the browser test suite |

> **Legend:** 🟢 on by default · ⚪ off by default

---

## 🔧 Properties and options

### 🔵 Grid properties

| Property | What it does | Default |
|---|---|---|
| **ID** | Unique ID for the grid. *Required* | — |
| **Data Source** | Data that fills the grid. *Required* | — |
| **No Auto Load** | Disable auto-load of the grid | ⚪ `false` |
| **Theme** | `Alpine`, `Balham`, `Material`, `Quartz` or `Custom` | `Alpine` |
| **Dark Mode** | Dark variant of the theme | ⚪ `false` |
| **Locale** | English (EN), Russian (RU), Hebrew (HE), Portuguese (PT) | `EN` |

<details>
<summary><b>🎨 Using the Custom theme</b></summary>

<br>

Pick **Custom** to style AG Grid yourself. Copy `ag-theme-custom.css` to `public/css/ag-theme-custom.css`, include it in your layout, and override the CSS variables and classes AG Grid uses. That one file is the single place for all your overrides.

> [!TIP]
> If the search (magnifier) icon in a filter overlaps the text while typing, add this to your custom theme file:
>
> ```css
> .ag-input-wrapper:before {
>     content: unset !important;
> }
> ```

</details>

### 🟣 Columns

| Option | What it does | Default |
|---|---|---|
| **Minimum Width** | Minimum column width | `150` |
| **Resizable** | Columns can be resized | 🟢 `true` |
| **Sortable** | Columns are sortable | 🟢 `true` |
| **Case-Insensitive Sort** | Sort ignoring case | ⚪ `false` |
| **Filter** | Columns have a filter | 🟢 `true` |
| **Floating Filter** | Columns have a floating filter | 🟢 `true` |
| **Column Hover Highlight** | Highlight the hovered column | 🟢 `true` |
| **Suppress Movable Columns** | Disable moving columns | ⚪ `false` |
| **Hide ID Field** | Hide the ID field in the grid | ⚪ `false` |
| **Numeric Column Align** | Align numeric columns to the right | ⚪ `false` |

### 🟡 Paging and rows

| Option | What it does | Default |
|---|---|---|
| **Pagination** | Enable pagination | 🟢 `true` |
| **Auto Pagination** | Enable automatic pagination | ⚪ `false` |
| **Page Limit Selectors** | Page sizes offered. Set to `false` to hide the selector | `[20,50,100]` |
| **Page Limit** | Rows per page | `20` |
| **Row Selection** | `Single` or `Multiple` | `Multiple` |
| **Suppress Row Click Selection** | Don't select a row on click | ⚪ `false` |
| **Row Height** | Row height in pixels | `Auto` |
| **Auto Height** | Height follows the cell content | ⚪ `false` |
| **Wrap Text** | Wrap long text in cells | ⚪ `false` |
| **Center Align (V)** | Vertically centre cell data | ⚪ `false` |
| **Animate Rows** | Animate row changes | ⚪ `false` |

### 🟠 Header

| Option | What it does | Default |
|---|---|---|
| **Header Height** | Header row height in pixels | `Auto` |
| **Wrap Header Text** | Wrap long headers | 🟢 `true` |
| **Auto Header Height** | Header height follows its content | 🟢 `true` |

**📌 Sticky header and horizontal scrollbar**

| Option | What it does | Default |
|---|---|---|
| **Fixed Header** | Enable a sticky header | ⚪ `false` |
| **Header Offset** | Offset from the top of the viewport (optional) | `100` |
| **Topbar Class** | Class to measure the offset from, e.g. `topbar` (optional) | `topbar` |
| **Topbar Offset** | Topbar offset | `80` |
| **Fixed Horizontal Scroll** | A floating horizontal scrollbar that stays at the bottom | ⚪ `false` |
| **Fixed Horizontal Scroll Width** | Width of that scrollbar | `80%` |

### 🟢 Export

| Option | What it does | Default |
|---|---|---|
| **CSV Export** | Enable export to CSV | 🟢 `true` |
| **PDF Export** | Enable export to PDF | ⚪ `false` |
| **Trim Export Data** | Trim exported data | ⚪ `false` |
| **Exclude Hidden Fields** | Leave hidden fields out of the CSV export | ⚪ `false` |
| **Exclude Fields CSV** | Fields to leave out of the CSV export | `null` |
| **Remove HTML from Export** | Strip HTML tags from CSV/PDF, `<br>` becomes a newline | ⚪ `false` |

### 🔴 Dates, language and loading

| Option | What it does | Default |
|---|---|---|
| **Enable RTL** | Right-to-left layout, for Hebrew and Arabic | ⚪ `false` |
| **Timezone** | Timezone for date fields, chosen from a dropdown | `Local` |
| **Date Format** | How dates display. Tokens: `yyyy` `yy` `MMMM` `MMM` `MM` `M` `dddd` `ddd` `dd` `d` `HH` `H` `hh` `h` `mm` `m` `ss` `s` `SSS` (milliseconds) `A` `a`. Example: `dd/MM/yyyy hh:mm:ss.SSS A` | `dd/MM/yyyy hh:mm A` |
| **Filter Field ID** | ID of the search field used by the quick filter (call it from a Dynamic Event on the field's `change`) | `search_field` |
| **Loading Overlay** | Show a loading overlay | ⚪ `false` |
| **Loading Overlay Duration** | Overlay duration in ms | `500` |

### ⚫ Events

Enable these, then use them in **Dynamic Events → Grid Events**.

| Option | Event it enables | Default |
|---|---|---|
| **Row Click Events** | Row Clicked | ⚪ `false` |
| **Row Double Click Events** | Row Double Clicked | ⚪ `false` |
| **Enable Row Selection** | Checkbox Checked / Checkbox Unchecked | ⚪ `false` |
| **Enable Row Status Toggle** | Row status toggle events (Checkbox Checked / Unchecked) | ⚪ `false` |

### 🧰 Advanced

| Option | What it does | Default |
|---|---|---|
| **Suppress Menu Hide** | Don't hide the column menu | ⚪ `false` |
| **Suppress Model Update** | Skip automatic reprocessing of grouping, filters, aggregation and sorting after update transactions | ⚪ `false` |
| **Enable Cell Expressions** | Allow expressions in cell values | ⚪ `false` |
| **Suppress Aggregation Function in Header** | Hide the aggregation function in column headers | ⚪ `false` |
| **Suppress Clipboard Paste** | Disable pasting from the clipboard | ⚪ `false` |
| **Suppress Scroll on New Data** | Don't scroll to newly added data | ⚪ `false` |
| **Suppress Property Names Check** | Skip the duplicate property names check | ⚪ `false` |

---

## 📚 Feature guides

Click a guide to expand it.

<details>
<summary><b>🖍️ Data type overrides</b></summary>

<br>

Override the auto-detected data type of specific fields.

| Column | Meaning |
|---|---|
| **Field** | The field to override |
| **Type** | `number`, `text` or `date` |

</details>

<details>
<summary><b>🌈 Style formatting: text, cell and row colors</b></summary>

<br>

**Text and cell colors.** Colour column data when a condition is met.

| Column | Meaning |
|---|---|
| **Field** | The field to style, e.g. `first_name` or `status` |
| **Condition** | When to apply it, e.g. `status==false` or `name==K den`. You can also give a function that returns true or false |
| **Color** | HEX (`#FF0000`) or a named colour (`red`) |
| **Area** | `text` (cell text) or `cell` (cell background) |
| **Font** | `normal`, `italic` or `bold` |

**Row colors.** The same idea for whole rows: a **Condition** (a plain condition, or a function) and a **Color** (HEX or named).

For a function, type its call in the condition field (e.g. `jsTest()`) and define it on the page. The row data is the first argument:

```html
<script>
  function jsTest(data) {
    return (data.status == 'success');
  }
</script>
```

</details>

<details>
<summary><b>💬 Tooltips: text and rich HTML</b></summary>

<br>

**Basic tooltips**

| Column | Meaning |
|---|---|
| **Field** | The field to give a custom tooltip |
| **Tooltip** | `yes` or `no` |

- **Custom Tooltip Text** (textbox): a global tooltip for every field without its own configuration.
- **Tooltip Show Delay** (number, default `2000`): milliseconds before a tooltip appears. A longer delay avoids accidental tooltips.

**Advanced tooltips with JavaScript functions** (full HTML)

| Column | Meaning |
|---|---|
| **Field** | The field to apply the function to |
| **Function** | Name of your function that returns the tooltip HTML |

You get custom HTML with styling and images, content built from the row data, automatic HTML detection, and on-demand generation for speed.

```html
<script>
  // Basic HTML tooltip
  function generateTooltip(data) {
    return `
      <div style="max-width: 250px; font-family: Arial, sans-serif;">
        <h4 style="margin: 0 0 8px 0; color: #333; font-size: 14px;">
          ${data.title}
        </h4>
        <p style="margin: 0 0 8px 0; font-size: 12px; color: #666;">
          ${data.description}
        </p>
        <hr style="margin: 8px 0; border: none; border-top: 1px solid #eee;">
        <div style="font-size: 11px; color: #888;">
          ID: ${data.id} | Status: ${data.status}
        </div>
      </div>
    `;
  }

  // Rich tooltip with images and styling
  function generateStatusTooltip(data) {
    const statusColor = data.status === 'active' ? '#28a745' : '#dc3545';
    const statusIcon = data.status === 'active' ? '✓' : '✗';

    return `
      <div style="max-width: 300px; padding: 12px; background: white; border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);">
        <div style="display: flex; align-items: center; margin-bottom: 12px;">
          <div style="width: 32px; height: 32px; border-radius: 50%; background: ${statusColor}; display: flex; align-items: center; justify-content: center; color: white; font-weight: bold; margin-right: 12px;">
            ${statusIcon}
          </div>
          <div>
            <div style="font-weight: bold; font-size: 16px; color: #333;">${data.name}</div>
            <div style="font-size: 12px; color: ${statusColor}; font-weight: 500;">${data.status.toUpperCase()}</div>
          </div>
        </div>
        <div style="border-top: 1px solid #eee; padding-top: 8px;">
          <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 8px; font-size: 11px;">
            <div><strong>ID:</strong> ${data.id}</div>
            <div><strong>Type:</strong> ${data.type}</div>
            <div><strong>Created:</strong> ${new Date(data.created_at).toLocaleDateString()}</div>
            <div><strong>Updated:</strong> ${new Date(data.updated_at).toLocaleDateString()}</div>
          </div>
        </div>
      </div>
    `;
  }
</script>
```

</details>

<details>
<summary><b>🧮 Data manipulation</b></summary>

<br>

**Advanced Data Manipulation.** Swap in values from another data source.

| Column | Meaning |
|---|---|
| **Field** | The field to change |
| **Data** | The new data source or value (e.g. a Server Connect array or JSON data source) |
| **Property** | The property within the data source to use (input parameter array) |
| **Output** | The output value for the field (output parameter, like a where clause) |
| **Area** | `cell` (cell text) or `tooltip` (tooltip text) |

**Data Manipulation.** Replace specific values.

| Column | Meaning |
|---|---|
| **Field** | The field to change |
| **Value** | The value to replace |
| **New Value** | What to show instead |
| **Area** | `cell` or `tooltip` |

- **Amount Fields** (textbox, default `null`): fields that get comma separation and float parsing.
- **Amount Field Precision** (number, default `2`): precision for currency fields.

**Display Data Manipulation.** Add custom text or combine fields.

*Using field data*

| Column | Meaning |
|---|---|
| **Field** | The field to change |
| **Data** | The value to show, e.g. `%first_name% %last_name%` |

*Using a JS function*

| Column | Meaning |
|---|---|
| **Field** | The field to change |
| **Function** | Name of a function that returns the cell HTML, e.g. `jsChanges` |

```html
<script>
  function jsChanges(data) {
    const html = `
      <div style="color: red; line-height: 2;">${data.code}</div>
      <div style="color: green; line-height: 2;">This is a new line in green.</div>`;
    return html;
  }
</script>
```

> [!TIP]
> Column filters, the floating filter row and the quick filter match the text this function renders (HTML tags removed, `<br>` treated as a line break), so searching for a word that is visible in the cell finds the row. This applies to text columns. Number and date columns keep filtering on their raw value. Columns whose raw value is a JSON array/object are matched against their JSON text.

</details>

<details>
<summary><b>🏷️ Custom headers and widths</b></summary>

<br>

**Custom Headers**

| Column | Meaning |
|---|---|
| **Field** | The column to rename |
| **Name** | The header text to show |

**Custom Widths**

| Column | Meaning |
|---|---|
| **Field** | The column to size |
| **Min Width** | Minimum width |
| **Max Width** | Maximum width |

</details>

<details>
<summary><b>✏️ Inline editing</b></summary>

<br>

| Setting | What it does |
|---|---|
| **Editable Fields** | Make specific cells editable. Comma-separated field names |
| **Editable Cells** | Make all cells editable (default ⚪ `false`) |
| **Editable Rows** | Make entire rows editable (default ⚪ `false`) |
| **Configure Selector Editors** | Turn on static and dynamic dropdown editors |

**Static Selectors**

| Column | Meaning |
|---|---|
| **Field** | The field that gets a dropdown |
| **Options** | JSON options, e.g. `{"1": "Angie", "2": "Radar"}` |

**Dynamic Selectors**

| Column | Meaning |
|---|---|
| **Field** | The field that gets a dropdown |
| **Options Field** | A field that holds the options, e.g. `{"1": "Angie", "2": "Radar"}`. Lets every row have different options |

</details>

<details>
<summary><b>🙈 Hide fields and filters</b></summary>

<br>

Choose **Hide Components** to reveal these inputs. Each takes comma-separated names.

| Input | Hides |
|---|---|
| **Hide Fields** | The named fields |
| **Hide Filters** | The named filters |
| **Hide Sort Filters** | The named sort filters |

</details>

<details>
<summary><b>📱 Compact view</b></summary>

<br>

| Option | What it does | Default |
|---|---|---|
| **Compact View** | Turn compact view on or off | ⚪ `false` |
| **Grid Size** | Number of columns in each row | `3` |
| **Grid Item Height** | Height of each item | `20` |

</details>

<details>
<summary><b>🧱 Column groups and total row footer</b></summary>

<br>

**Column Groups** organise columns into a more structured presentation. Turn on **Group Configuration**, then add groups:

| Setting | Meaning |
|---|---|
| **Group Name** | A name for the group |
| **Start Field** | First field in the group |
| **End Field** | Last field in the group |

**Total Row Footer** shows totals and counts of chosen columns.

| Setting | What it does | Default |
|---|---|---|
| **Columns To Count** | Comma-separated columns to count. Counts unique values by default | — |
| **Count Non-Unique** | Count non-unique values too | — |
| **Columns To Sum** | Comma-separated columns to add up | — |
| **Fixed Footer** | Keep the totals row fixed | ⚪ `false` |

</details>

<details>
<summary><b>🔎 Preset filters and sort orders</b></summary>

<br>

Preset filters and sorting for when the grid first renders.

**Set Filters** (toggle, ⚪ `false`) with a **Custom Filters** grid:

| Column | Meaning |
|---|---|
| **Field** | The column to filter |
| **Filter Type** | `Starts With`, `Less Than`, `Date From`, `Greater Than`, `Equals` or `Contains` |
| **Filter Value** | The value to filter by |

**Set Sort Orders** (toggle, ⚪ `false`) with a **Custom Sort Orders** grid:

| Column | Meaning |
|---|---|
| **Field** | The column to sort |
| **Sort Order** | Ascending or Descending |

</details>

<details>
<summary><b>🎛️ Actions column and action buttons</b></summary>

<br>

Turn on **Enable Actions** to configure the buttons in the Actions column.

| Setting | What it does | Default |
|---|---|---|
| **Pin Actions Column** | Keep it fixed while scrolling horizontally | — |
| **Actions Column Position** | Where the column sits | `Right` |
| **Actions Column Min Width** | Minimum width (px) | `80` |
| **Actions Column Max Width** | Maximum width (px) | `null` |

**Built-in buttons:** ✏️ **Edit**, 👁️ **View**, 🗑️ **Delete**. **Custom buttons:** **Button 1** to **Button 20**. Every button has the same settings, where `[i]` stands for the button:

| Setting | What it does |
|---|---|
| **[i] Action Button** | Show the button's options |
| **[i] Action Button Title** | The button title |
| **[i] Action Button Tooltip** | The tooltip text |
| **[i] Action Button Class** | CSS class for the button |
| **[i] Action Button Icon Class** | CSS class for the button's icon |
| **[i] Action Button Condition** | When to show the button |

Condition examples: `code==TEST`, `status==COMPLETED||status==FINISHED`, `status==COMPLETED&&user_status==true`.

> [!TIP]
> A button tooltip can call a function. Define it and put its name in the Tooltip, e.g. `getEditTooltip()`. The row data arrives as the first argument: `getEditTooltip(data)`.

**Button Class Toggles** add a class to an action button based on row data, e.g. `code==TEST`, `status==COMPLETED||status==FINISHED`, `status==COMPLETED&&user_status==true`. You can also give just a field name (e.g. `status`) and it applies when the value is present or true.

**Button Icon Class Toggles** work the same way but apply classes to the icons inside the action buttons, so icons can change with the row data.

</details>

---

## ⚡ Action attributes

Trigger these from Dynamic Events or App Connect actions.

| | Action | What it does |
|---|---|---|
| ▶️ | **Load** | Load the grid yourself. Use with **No Auto Load** to wait until specific data or elements are ready, or to refresh on purpose |
| 🔄 | **Reload** *(Beta)* | Transactional update of client-side data after comparing old and new datasets. Use with **No Auto Load**: on edit or update, run a Server Connect load, then on success run Reload |
| 📤 | **Export** | Export grid data from your own button instead of the built-in top-left one (see below) |
| 💾 | **Save Column State** | Save column visibility and order to browser local storage |
| ♻️ | **Reset Column State** | Return columns to the default state |
| 📌 | **Pin Columns to Left** | Freeze one or more columns on the left while scrolling horizontally |
| 🙈 | **Hide Columns** | Hide one or more columns |
| 📥 | **Import File Data** | Import CSV or XLSX into the grid. Set the **File Field ID** |
| ☑️ | **Get Selected Rows** | Put the selected rows in the `selectedRows` variable for other modules |
| ⚡ | **Quick Filter** | Filter rows by comparing against all columns, using the **Filter Field ID**. Works alongside column filters |
| 🔍 | **Get Applied Filters** | Store the current filters in the `filterState` property (field names as keys), to show, log or save them |
| 📋 | **Get Filtered Data** | Return only the rows that match the active filters |
| 🎯 | **Apply Filters** | Apply a filter model from code, no user input. Updates `filterState` |
| 🧹 | **Clear Filters** | Remove all filters and clear `filterState` |

**📤 Export format.** Choose from the dropdown: `csv` (default), `pdf` or `xls` (Excel `.xlsx`).
Exports respect the saved column state: columns come out in the order the user arranged, and hidden columns are left out. With no saved state it falls back to the default columns.

**💾 Save Column State and Hide Fields.** Columns hidden through **Hide Fields** or **Hide ID Field** always follow those settings, even after a layout is saved. A page can therefore show or hide a column based on other data (for example, only for certain processors) without a saved layout overriding it.

---

## 💡 Examples

<details>
<summary><b>🔍 Filter management</b></summary>

<br>

**Get applied filters**
```javascript
// Retrieve current filters and store in filterState
agGrid.getAppliedFilters();

// Access the filters programmatically
const filters = agGrid.filterState;
console.log(filters);
// Output: { "name": { type: "Contains", filter: "John" }, "age": { type: "GreaterThan", filter: 30 } }
```

**Get filtered data**
```javascript
// Get all rows that match the current filters
const filteredData = agGrid.getFilteredData();

// Use for calculations, exports, or other operations
const totalRows = filteredData.length;
const avgAge = filteredData.reduce((sum, row) => sum + row.age, 0) / filteredData.length;
```

**Apply filters programmatically**
```javascript
// Apply single filter
agGrid.applyFilters({
  "status": { type: "Contains", filter: "Active" }
});

// Apply multiple filters
agGrid.applyFilters({
  "department": { type: "Contains", filter: "Sales" },
  "salary": { type: "GreaterThan", filter: 50000 },
  "joinDate": { type: "GreaterThan", filter: "2023-01-01" }
});
```

**Clear filters**
```javascript
// Remove all filters from the grid
agGrid.clearFilters();

// The filterState will be reset to an empty object
console.log(agGrid.filterState); // Output: {}
```

**Filter model structure**
```javascript
// Common filter types and their structures:

// Text filters
{ "name": { type: "Contains", filter: "John" } }
{ "name": { type: "NotContains", filter: "Smith" } }
{ "name": { type: "Equals", filter: "John Doe" } }

// Number filters
{ "age": { type: "GreaterThan", filter: 30 } }
{ "age": { type: "LessThan", filter: 65 } }
{ "age": { type: "Equals", filter: 35 } }

// Date filters (use date strings or timestamps)
{ "joinDate": { type: "GreaterThan", filter: "2023-01-01" } }
{ "joinDate": { type: "LessThan", filter: "2024-12-31" } }
```

</details>

<details>
<summary><b>✅ Validation, batch and bulk editing</b></summary>

<br>

**Cell editor validation**
```javascript
// Enable validation in your grid properties
enable_cell_editor_validation: true

// The grid will automatically validate based on column types
// For custom validation, you can override in column definitions
```

**Batch editing**
```javascript
// Enable batch editing
enable_batch_editing: true

// Users can now:
// 1. Edit multiple cells
// 2. Press Enter to commit all changes at once
// 3. Press Escape to cancel all pending changes
```

**Bulk editing**
```javascript
// Enable bulk editing with range selection
enable_bulk_editing: true

// Users can now:
// 1. Select multiple cells (Ctrl+click or drag)
// 2. Type a new value
// 3. Press Tab to apply to all selected cells
```

</details>

<details>
<summary><b>🌳 New filters tool panel and tree data drag & drop</b></summary>

<br>

**New filters tool panel**
```javascript
// Enable the new filters tool panel
enable_new_filters_tool_panel: true

// Benefits:
// - Access filters without opening column menus
// - Global filter controls (Apply/Clear/Reset)
// - Better for server-side filtering
```

**Tree data drag & drop**
```javascript
// Enable tree data drag and drop
tree_data_drag_drop: true

// Your data should have hierarchical structure:
// [
//   { id: 1, name: "Parent", orgHierarchy: ['Dept'] },
//   { id: 2, name: "Child", orgHierarchy: ['Dept', 'Team'] }
// ]
```

</details>

### 🏁 Best practices

1. **Performance:** start with basic features and enable enhancements gradually.
2. **Testing:** try new features in development before production.
3. **Bundle size:** keep an eye on the savings from the modular architecture.
4. **User experience:** combine features for better workflows:
   - Batch Editing + Validation for data entry
   - Filters Tool Panel with server-side data
   - Tree Data + Drag & Drop for hierarchies

---

## 🔒 Content Security Policy

The module runs under a strict CSP: no inline event handlers, and `style-src` without `'unsafe-inline'` through a page nonce.

### 🛡️ Styles with a nonce (recommended)

AG Grid v35 injects its theme CSS as `<style>` elements at runtime, so any policy without `'unsafe-inline'` used to break the grid. Since v2.1.8:

- The module ships `ag-grid-community.min.noStyle.js` under the existing `js/ag-grid-community.min.js` name. The with-styles build injected 14 `<style>` blocks at script load that cannot take a nonce, and AG Grid deleted them again the moment a grid initialised (they only serve legacy-theme mode, which this module never uses). Nothing visible changes and existing `<script>` links keep working: update the module in each project and the file is overwritten.
- It reads a page nonce and passes it to AG Grid (`styleNonce`) and to the module's own three `<style>` blocks. The nonce is page-global, as AG Grid requires, and is taken from `<meta name="csp-nonce" content="…">` or from any `<script nonce="…">` already on the page. Pages without a nonce behave exactly as before.

Generate a fresh random nonce **per response** (a fixed value is equivalent to `'unsafe-inline'`) and put it in both places:

```html
<meta name="csp-nonce" content="<nonce>">        <!-- layout <head> -->
```
```
Content-Security-Policy: style-src 'self' 'nonce-<nonce>'; img-src 'self' data:; font-src 'self' data:
```

`img-src data:` covers AG Grid's SVG icons, `font-src data:` the icon fonts embedded in the theme CSS. `script-src` needs nothing from the module (`'unsafe-eval'` only with `enable_cell_expressions`).

<details>
<summary><b>🖥️ Server examples: Express / Wappler NodeJS, nginx, PHP</b></summary>

<br>

**Express / Wappler NodeJS**: middleware registered before the page routes (in Wappler, a custom routes file under `extensions/server_connect/routes/` receives the Express `app`):

```js
const crypto = require('crypto');
app.use((req, res, next) => {
  res.locals.cspNonce = crypto.randomBytes(16).toString('base64');
  res.setHeader('Content-Security-Policy',
    `style-src 'self' 'nonce-${res.locals.cspNonce}'; img-src 'self' data:; font-src 'self' data:`);
  next();
});
```

and `<meta name="csp-nonce" content="<%= cspNonce %>">` in the EJS layout.

**nginx**: `set $csp_nonce $request_id;`, `add_header Content-Security-Policy "style-src 'self' 'nonce-$csp_nonce'; img-src 'self' data:; font-src 'self' data:" always;`, and inject it into the HTML with `sub_filter '__CSP_NONCE__' $csp_nonce; sub_filter_once off;` against `<meta name="csp-nonce" content="__CSP_NONCE__">` in the layout (`sub_filter` needs uncompressed upstream HTML: `proxy_set_header Accept-Encoding "";`).

**PHP**: `$nonce = base64_encode(random_bytes(16));` then `header("Content-Security-Policy: … 'nonce-$nonce' …");` and `<meta name="csp-nonce" content="<?= $nonce ?>">`.

</details>

### 🚫 No inline event handlers

The status toggle column (rendered when a grid has a `status` field and `row_status_event` is enabled) used to emit an inline `onclick="handleStatusToggle(...)"` per row. Inline handlers are blocked by any CSP without `'unsafe-inline'` in `script-src`, and cannot be allowed by hash because the attribute interpolates per-row data, so under a locked-down policy the toggle rendered but silently stopped firing `row_status_enabled` / `row_status_disabled`.

Since v2.1.7 the renderer emits `data-status-col` / `data-status-value` / `data-status-id` attributes, and one delegated `click` listener on the grid container dispatches the events. Behaviour is unchanged and no configuration or view changes are required.

- **No inline event handlers** on any documented rendering path, so `script-src` needs neither `'unsafe-inline'` nor per-row hashes.
- Toggle values are attribute-escaped rather than interpolated into a JavaScript string literal, closing a quote-breakout in the previous renderer.

> [!WARNING]
> The one exception is the legacy `clickCellRenderer`, reachable only by passing raw AG Grid column definitions through `column_defs` with `cellRenderer: 'clickCellRenderer'`. It still emits `onclick=` / `style=` and cannot be used under a strict policy.

<details>
<summary><b>#️⃣ Alternative without a nonce: hash allow-list</b></summary>

<br>

If a per-request nonce is not possible on your stack, every `<style>` block AG Grid and this module inject can be allowed by `'sha256-…'` hash instead. `node tests/csp-hashes.cjs` harvests them from the test scenarios and prints the `style-src` directive (helmet array form too). `--verify` reloads every scenario under that header and exits 1 on any violation.

Caveats, which are why the nonce is the recommended route:

- The hashes are bound to the exact bytes of `ag-grid-community.min.js` and `dmx-ag-grid.js`, so regenerate them after **any** upgrade of either.
- AG Grid injects component CSS lazily, so a feature the scenarios don't exercise can need one more hash (that component renders unstyled and the console names the hash).
- Hashes cover `<style>` elements only. Inline `style="…"` attributes in your own pages still need `style-src-attr` handling.

</details>

---

## 🆕 What's new

The full history is in [CHANGELOG.md](CHANGELOG.md).

| Version | Highlights |
|---|---|
| 🟢 **2.1.13** | CSV and XLS exports leave out `hide_fields` columns after a saved layout *(could previously export hidden sensitive columns)* |
| 🟢 **2.1.12** | New `SSS` token in `date_format` for milliseconds, e.g. `dd/MM/yyyy hh:mm:ss.SSS A` |
| 🟢 **2.1.11** | `hide_fields` wins over saved column state |
| 🔵 **2.1.9** | Filters match the text rendered by JS-rendered columns |
| 🔒 **2.1.8** | `style-src` without `'unsafe-inline'`, via a page nonce |
| 🔒 **2.1.7** | No inline event handlers (CSP compliance) |
| 🔥 **2.1.1** | AG Grid v35.1.0 · HTML tooltips · Suppress Model Update · single Export format dropdown (CSV, PDF, XLS) |

## 🔄 Upgrade notes

### From v34 to v35

> [!NOTE]
> The upgrade is **non-breaking**. Your existing grids should keep working without changes, and v35 removes no deprecated APIs.

**What changed internally**

- New automatic overlays for filtering and exporting are suppressed by default, to preserve existing overlay behaviour.
- Date and number filter range validation now enforces start < end.

**Recommended steps**

1. **Update the package.** No code changes required.
2. **Test your grids** to confirm they work as before.
3. **Test exports.** Check that CSV and PDF exports work.

---

## 🧪 Tests

A browser test suite lives in [`tests/`](tests). It covers rendering, editing, selection, exports, CSP and more, driven by headless Chrome.

```bash
node tests/serve.cjs                  # serve the project at http://localhost:8765/tests/index.html
node tests/run-all-puppeteer.cjs      # run every scenario (headless Chrome)
node tests/csp-hashes.cjs --verify    # check the strict CSP
```

See [tests/README.md](tests/README.md) and [tests/FINDINGS.md](tests/FINDINGS.md) for details and the last run's results.

---

## 📄 License & support

Released under the [MIT License](https://opensource.org/licenses/MIT).

Questions or problems? [Open an issue](https://github.com/cdmx-in/wappler_ac_ag_grid/issues) or visit **[cdmx.in](https://cdmx.in)**.

<div align="center">

Developed and maintained by **Roney Dsilva** · [cdmx.in](https://cdmx.in)

</div>
