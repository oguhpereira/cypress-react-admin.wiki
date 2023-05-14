## Commands documentation
This section provides an overview of the custom commands and utilities provided by Cypress React Admin.

### `getColumnBySource(source, type)`

Retrieves a column element by its source and type (head or body) in the data grid.

**Parameters:**

- `source` (string): The source of the column.
- `type` (string): The type of the column (head or body).

**Usage:**

```javascript
cy.getColumnBySource('columnSource', 'head');
cy.getColumnBySource('columnSource', 'body');
```

### `getFilterBySource(source)`

Retrieves a filter element by its source in the list view.

**Parameters:**

- `source` (string): The source of the filter.

**Usage:**

```javascript
cy.getFilterBySource('filterSource');
```

### `expandDatagridRow(lineNumber)`

Expands a row in the data grid by its line number.

**Parameters:**

- `lineNumber` (number): The line number of the row to expand.

**Usage:**

```javascript
cy.expandDatagridRow(0); // Expand the first row
```

### `expandAllDatagrid()`

Expands all rows in the data grid.

**Usage:**

```javascript
cy.expandAllDatagrid();
```

### `getRaInput(source)`

Retrieves an input element by its source in the React Admin form.

**Parameters:**

- `source` (string): The source of the input.

**Usage:**

```javascript
cy.getRaInput('inputSource');
```

Please note that these commands are provided by Cypress React Admin and can be used in your Cypress tests to interact with your React Admin application.
