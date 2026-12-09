<!-- lazysql 0.7.0 keybindings and usage, from the official README (MIT): https://github.com/jorgerojas26/lazysql -->
# lazysql

Config file: `~/.config/lazysql/config.toml`. Inside lazysql press `?` for every shortcut.

## Usage

> For a list of keyboard shortcuts press `?`

Open the TUI with:
```console
$ lazysql
```

To launch lazysql with the ability to pick from the saved connections.
```console
$ lazysql [connection_url]
```

To launch lazysql and connect to database at [connection_url].

```console
$ lazysql --read-only [connection_url]
```

To launch lazysql in read-only mode.

### Connect to a DB

1. Start `lazysql`
2. Create a new connection (press `n`)
3. Provide a name for the connection as well as the URL to connect to (see example connection URL)
4. Connect to the DB (press `<Enter>`)

If you already have a connection set up:
1. Start `lazysql`
2. Select the right connection (press `j` and `h` for navigation)
3. Connect to the DB (press `c` or `<Enter>`)

### Create a table

There is currently no way to create a table from the TUI.
However you can run the query to create the table as a SQL-Query,
inside the SQL Editor.

You can update the tree by pressing `R`, so you can see your newly created table.

### Execute SQL queries

1. Press `<Ctrl+E>` to open the built-in SQL Editor
2. Write the SQL query
3. Press `<Ctrl+R>` to execute the SQL query

> To switch back to the table-tree press `H`
>
> After executing a `SELECT`-query a table will be displayed under the SQL-Editor
> with the query-result. \
> To switch focus back to SQL-Editor press `/`

### Open/view a table

1. Expand the table-tree by pressing `e` or `<Enter>`
2. Select the table you want to view
    - next node `j`
    - previous node `k`
    - last node `G`
    - first node `g`
3. Press `<Enter>` to open the table

> To switch back to the table-tree press `H` \
> To switch back to the table press `L`

### Filter rows

1. [Open a table](#openview-a-table)
2. Press `/` to focus the filter input
3. Write a `WHERE`-clause to filter the table
4. Press `<Enter>` to submit your filter

> To remove the filter, focus the filter input (press `/`) and press `<Esc>`.

### Hide columns

In a table's Records view, press `V` (**visibility**) or click **Columns [V]**
in the pagination bar. A compact picker lets you choose which columns to show:

- **Space** or click a column to toggle its checkbox.
- **↑/↓** or **j/k** to move; **/** to find a column by name.
- **A** or **All** to restore every column, including those outside the search.
- **N** or **None** to clear every checkbox, then pick the few columns you want.
- **Enter** or **Apply** to save; **Esc** or **Cancel** to discard changes.
- **Tab / Shift+Tab** to move between the list, search, and buttons.

Applying requires at least one visible column. The picker title shows how many
are visible and the records footer how many are hidden. On wide tables, `V` →
`N` → **Space** on the columns you want → `Enter` narrows the view quickly.
Choices are remembered across restarts for each connection, database, and table,
including schema-qualified table names. New columns are visible by default.

This is display-only: queries still fetch all columns, and editing, primary keys,
the row sidebar, row copies, and CSV exports retain the complete data. SQL editor
results and metadata views are unaffected.

Preferences are stored under `[hidden_columns]` in the active configuration file
(the project `.lazysql.toml` when present, otherwise the global config). The
shortcut can be customized with `ColumnVisibility` in `[keymap.Table]`.

### Jump to a referenced row (Foreign Key Jump)

Columns that belong to a foreign key are underlined in the header, and the
values you can follow are underlined too. Cells with pending changes (inserted,
edited or deleted rows) are not marked.

1. [Open a table](#openview-a-table)
2. Press `1` to switch to the record tab
3. Move to the underlined foreign key cell you want to follow
4. Press `<Enter>` to jump to the referenced row

The referenced table opens in a new tab (or is focused, if it is already open)
with a filter prefilled for the referenced value, so only the matching rows are
shown: `WHERE <referenced_column> = '<value>'`.

> To switch tabs press `[` or `]`, to switch back to the table-tree press `H`.

Notes:

- Only single-column foreign keys can be followed. Composite foreign keys
  (constraints spanning multiple columns) are ignored.
- Cells whose value is `NULL`, `EMPTY` or `DEFAULT` have nothing to follow, so
  `<Enter>` does nothing on them.
- Supported providers: PostgreSQL, SQLite and SQL Server (MSSQL). MySQL tables
  do not expose the foreign key information needed for the jump.
- On a cell that supports a Foreign Key Jump, `<Enter>` follows the relation
  instead of opening the JSON viewer, even when `EnterOpensJSONViewer` is enabled.

### Insert a row

1. [Open a table](#openview-a-table)
2. Press `1` to switch to the record tab
3. Press `o` to insert a new row
4. Fill out all columns
5. Press `<Ctrl+S>` to save the changes

### Edit a column

1. [Open a table](#openview-a-table)
2. Press `1` to switch to the record tab
3. Move to the cell you want to edit
4. Edit the value:
    - press `c` to edit it inline, then press `<Enter>` to submit
    - press `e` to edit it in your editor, then save and quit the editor
5. Press `<Ctrl+S>` to save the changes

### Copy rows

1. [Open a table](#openview-a-table)
2. Move to a row and press `<Space>` to mark it. Repeat for nonadjacent rows (press `<Space>` again to unmark). For a contiguous range, press `v` and move up or down: the highlighted selection grows with the cursor. Press `<Space>` to add that range to your marks, or `<Esc>` (or `v`) to cancel it.
3. Press `Y` while selecting a range to copy it directly, without committing marks. Otherwise, `Y` copies marked rows or, with no marks, the current row. Choose SQL (`s`), Markdown (`m`), JSON (`j`), or CSV (`c`). CSV and Markdown include column headers; JSON is an array of objects. SQL produces an `INSERT` in a records table, or a standalone `VALUES` statement in SQL editor results (which have no target table).

This works in both records tables and SQL editor results. `y` is unchanged: it copies marked rows as tab-separated values, or the selected cell when no rows are marked. Marks are cleared when results reload.

### Export to CSV

#### From Table View

1. [Open a table](#openview-a-table)
2. Apply filters or sorting as needed
3. Press `E` to open the export dialog
4. Optionally modify the file path and batch size
5. Select export scope:
   - Export Current Page: Export only the currently displayed rows
   - Export All Records: Fetch and export all records from the table

> Batch size (default: 10000): When exporting all records, data is fetched in batches to avoid timeout or memory issues with large tables. Increase for faster exports, decrease if you encounter any errors.
>
> The default file path is `~/Downloads/{database}_{table}_{timestamp}.csv`.

#### From SQL Editor

1. [Execute a SQL query](#execute-sql-queries)
2. Press `E` to open the export dialog
3. Optionally modify the file path
4. Select **Export Visible Results** to save the rows currently shown
5. For replay-safe/read-only statements, select **Export All Results** to reexecute the query and stream every row

> Export All Results may reexecute the query and may take significant time. Unknown or potentially mutating statements offer visible-results export only. Press `Esc` during an export to cancel it; a cancelled or failed export leaves the requested destination unchanged.


