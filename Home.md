
# PrelimSheet JavaScript Component Documentation

## Overview

The `PrelimSheet` component is a JavaScript-based lightweight spreadsheet library designed for creating and manipulating spreadsheets directly within a web page. It provides essential features like setting cell values, adjusting cell types, resizing rows and columns, and managing user roles for editing permissions. This documentation will walk you through the key elements, classes, methods, and how to use this component in your projects.

## Demo Example

To use the `PrelimSheet` component, include the following code in your HTML file:

```html
<!DOCTYPE html>
<html>
<head>
    <title>PrelimSheet Example</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
    <link rel="stylesheet" type="text/css" href="prelimsheet.css">
    <script src="prelimsheet.js"></script>
    <style>
        #div_id5 {
            width: 900px;
            height: 600px;
            overflow: auto;
            border: 1px dashed #ccc;
            padding: 15%;
            left: 100px;
        }
    </style>    
</head>
<body>
    <h1>PrelimSheet demo</h1>
    <div id="div_id5" style="padding: 5%;">
        <script>
            const spreadsheet = new TPRELIMSHEET("almafák");
        </script>
    </div>

    <button id="setAdminRoleBtn" class="btn btn-primary" onclick="setAdmin()">Set Role to Admin</button>
    
    <script>
        spreadsheet.setUser("hgabor47", ["user"]);
        sheet = spreadsheet.addSheet("Almafa");
        sheet.setSize(20, 30);
        sheet.setCellValue("B4", "Hello World!");
        sheet.getCell("C5").readOnly(true);
        sheet.setCellValue("A1", 5, "Num");
        sheet.setColWidth('C', 300);
        sheet.setRowHeight('6', 100);
        sheet.getCell("B4").setRole(["admin"]);
        sheet.setCellType(_CellTypes.TEXT, "A5:C9");
        sheet.getCell("B6").info = "<strong>Important:</strong> This is an important message!";
        sheet.getCell("B6").showInfo(true);

        function setAdmin() {
            spreadsheet.setUser("hgabor47", ["admin", "user"]);
            sheet.getCell("E2").celltype = _CellTypes.TEXT;
        };
    </script>
</body>
</html>
```

## Classes

### `TPRELIMSHEET`

- **Description**: This is the main class that represents the entire spreadsheet. It manages sheets, user roles, and interactions with cells.
- **Constructor**: 
  ```javascript
  constructor(workbookname, domid = null)
  ```
  - `workbookname` (string): The name of the workbook.
  - `domid` (string, optional): The ID of the DOM element where the spreadsheet will be rendered. If `null`, it defaults to the parent element of the current script.

- **Methods**:
  - `addSheet(name)`: Adds a new sheet with the given `name`.
  - `getCellDOM(cellId)`: Returns the DOM element of a cell by its ID.
  - `setUser(username, roles)`: Sets the username and roles for user-based permissions.

### `TSHEET`

- **Description**: Represents a single sheet within the workbook. It handles rows, columns, and cell data.
- **Constructor**:
  ```javascript
  constructor(parent, name = '')
  ```
  - `parent` (TPRELIMSHEET): The parent `TPRELIMSHEET` instance.
  - `name` (string): The name of the sheet.

- **Methods**:
  - `setSize(rows, cols)`: Sets the size of the sheet by specifying the number of rows and columns.
  - `setCellValue(cellId, value, valuetype = "string")`: Sets the value of a specific cell.
  - `setCellType(celltype, area = "")`: Defines the type of cells within a specified area.
  - `getCell(cellId)`: Retrieves a `TCELL` instance by its ID.

### `TCELL`

- **Description**: Represents an individual cell within a sheet. It manages cell content, editing, and roles.
- **Constructor**:
  ```javascript
  constructor(DOMDIV, sheet, row, colindex)
  ```
  - `DOMDIV` (Element): The DOM element where the cell is rendered.
  - `sheet` (TSHEET): The parent sheet.
  - `row` (TROW): The parent row.
  - `colindex` (number): The column index of the cell.

- **Methods**:
  - `setValue(value)`: Sets the cell's value.
  - `getValue()`: Gets the cell's current value.
  - `editCell()`: Initiates the editing process for the cell.
  - `setRole(roles)`: Assigns roles that are allowed to edit the cell.
  - `readOnly(yes = true)`: Sets the cell as read-only.
  - `showInfo(yes = true)`: Displays or hides information related to the cell.

### `TROW`

- **Description**: Represents a row in the sheet. It manages the height of the row and the cells it contains.
- **Constructor**:
  ```javascript
  constructor(sheet, name)
  ```
  - `sheet` (TSHEET): The parent sheet.
  - `name` (string): The name of the row.

- **Methods**:
  - `setHeight(px)`: Sets the height of the row in pixels.

### `TCOL`

- **Description**: Represents a column in the sheet. It manages the width of the column and interacts with cells within it.
- **Constructor**:
  ```javascript
  constructor(sheet, colindex)
  ```
  - `sheet` (TSHEET): The parent sheet.
  - `colindex` (number): The index of the column.

- **Methods**:
  - `setWidth(px)`: Sets the width of the column in pixels.

## Cell Types (`_CellTypes`)

- **Description**: Enum-like object defining the different types of cells available in the spreadsheet.
- **Values**:
  - `NONE`: No specific type.
  - `TEXT`: Text cell, editable as a textarea.
  - `COMBOBOX`: Cell with a dropdown selection.
  - `IMAGELINK`: Cell containing an image or link.

## Usage Example

Here is a simple usage example that shows how to create a spreadsheet, add a sheet, set cell values, and define user roles:

```javascript
const spreadsheet = new TPRELIMSHEET("ExampleWorkbook");

// Set the user with roles
spreadsheet.setUser("username", ["user"]);

// Add a new sheet
const sheet = spreadsheet.addSheet("Sheet1");

// Set the size of the sheet to 10 rows and 5 columns
sheet.setSize(10, 5);

// Set values in specific cells
sheet.setCellValue("A1", "Hello, World!");
sheet.setCellValue("B2", "This is a test", "string");

// Make cell B2 read-only
sheet.getCell("B2").readOnly(true);

// Define roles for editing cell B2
sheet.getCell("B2").setRole(["admin"]);

// Set the type of cells in a specific area
sheet.setCellType(_CellTypes.TEXT, "A1:B5");
```

## Conclusion

The `PrelimSheet` component provides a robust and lightweight framework for integrating spreadsheet-like functionality into web applications. With features like dynamic cell editing, user roles, and customizable cell types, it can be a powerful tool for creating interactive and data-driven interfaces.
