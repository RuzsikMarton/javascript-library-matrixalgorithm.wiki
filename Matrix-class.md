
<img width="200" alt="Screenshot 2025-03-14 at 17 17 31" src="https://github.com/user-attachments/assets/1a005363-fc96-403b-892a-b0ad15132a73" />

***
A `Matrix` is a **2D array** of `MatrixElement` objects. It provides functionality to display, manipulate, and highlight individual matrix elements, as well as manage indexing, looping, and size adjustments. Each element can be accessed using **row and column indexes** in square brackets (matrix.elements[row][col]). Once an individual element is accessed, you can use all the **properties and methods** of the `MatrixElement` object.
```javascript
renderer.get("matrix").elements[0][0].value = 10;
renderer.get("matrix").elements[0][0].maxValue = 25;
renderer.get("matrix").elements[0][0].changeable = true;
renderer.get("matrix").elements[2][1].setGreenColor();
renderer.get("matrix").elements[2][1].changeable = false;
```
***
### Constructor
**_Matrix (name, values)_**
> Creates a `Matrix` object with a name, initial values. The elements of the matrix created with this constructor will **not be changeable** by default. If you want users to modify them, you need to set the **changeable property** of the MatrixElement objects to true.
> * _name_ (string): The identifier for the matrix. This name is displayed below the matrix.
> * _values_ (2D array of numbers): A two-dimensional array defining the **initial values** of the matrix elements. The number of rows and columns in this array determines the size of the matrix.
> 
> **Example:**
> ```javascript
> const matrixValues = [
>     [10, 20, 30],
>     [40, 50, 60],
>     [70, 80, 90]
> ];
> 
> const matrixA = new matrixvis.Matrix("A", matrixValues);
> matrixA.x = 100;
> matrixA.y = 200;
> renderer.add(matrixA, "A");
> ```
> This creates a 3×3 matrix named "A", where all elements are not changeable.

_**Matrix (name, values, changeable)**_
> Creates a `Matrix` object with a name, initial values and sets all elements to be changeable or not changeable, depending on the changeable parameter.
> * _name_ (string): The identifier for the matrix. This name is displayed below the matrix.
> * _values_ (2D array of numbers): A two-dimensional array defining the **initial values** of the matrix elements. The number of rows and columns in this array determines the size of the matrix.
> * _changeable_ (boolean): If true, users can modify the values of matrix elements. If false, elements remain static. You can later modify each MatrixElement’s changeable property individually.
> 
> **Example:**
> ```javascript
> const matrixB = new matrixvis.Matrix("B", [
>     [5, 10, 15],
>     [20, 25, 30]
> ], true);  
> 
> matrixB.x = 150;
> matrixB.y = 250;
> renderer.add(matrixB, "B");
> ```
> This creates a 2×3 matrix named "B", where all elements are changeable.

> [!NOTE]
> **Alternative Way to Create a Matrix**
> 
> A `Matrix` can be created **without specifying each value** manually, thanks to the _createMatrix(values)_ function inside the Matrix class. If an element is not explicitly defined in the values array, it will be **automatically initialized to 0**.
> ```javascript
> const A = new matrixvis.Matrix("A", [[0,0,0,0],[],[],[]], true);
> ```
> * In this case, only the **first row is defined** ([0, 0, 0, 0]), while the remaining rows are empty arrays ([]). The empty rows will be automatically populated.
> * The **first array (row) must be defined** to determine the number of columns in the matrix.

### Properties
**_x_**
> Defines the **X coordinate** of the `Matrix` on the canvas. This determines the **horizontal position** of the matrix. The registration point of the matrix is at the center of the [0][0] element, marked by a red cross in the image above.
> 
> **Example:**
> ```javascript
> renderer.get("A").x = 100;
> ```

**_y_**
> Defines the **Y coordinate** of the `Matrix` on the canvas. This determines the **vertical position** of the matrix. The registration point of the matrix is at the center of the [0][0] element, marked by a red cross in the image above.
> 
> **Example:**
> ```javascript
> renderer.get("A").y = 150;
> ```

**_rows_**
> The **number of rows** in the matrix. It is determined based on the number of arrays in the values array.
> 
> **Example:**
> ```javascript
> const r = renderer.get("A").rows;
> console.log(r);
> ```

> [!CAUTION]
> This property is only for reading, **DO NOT change** the value of this property!

**_cols_**
> The **number of columns** in the matrix. It is determined based on the length of the first row in the values array.
> 
> **Example:**
> ```javascript
> const c = renderer.get("A").cols;
> console.log(c);
> ```

> [!CAUTION]
> This property is only for reading, **DO NOT change** the value of this property!

**_showRowIndexes_**
> If true (default value), row indexes are displayed alongside the matrix elements. The gray index numbers are shown on the left of the `Matrix`. By setting this property to false, the gray numbers will be hidden.
> 
> **Example:**
> ```javascript
> renderer.get("A").showRowIndexes = false;
> ```

**_showColIndexes_**
> If true (default value), column indexes are displayed alongside the matrix elements. The gray index numbers are shown on top of the `Matrix`. By setting this property to false, the gray numbers will be hidden.
> 
> **Example:**
> ```javascript
> renderer.get("A").showColIndexes = false;
> ```

### Methods
**_randomize(min, max)_**
> Assigns **random values** within a specified range to all elements in the matrix.
> * _min_ (_number_, optional): the minimum of the random value.
> * _max_ (_number_, optional): the maximum of the random value.
> 
> If _min_ and _max_ are not specified, the matrix will use its default minValue and maxValue.
> 
> **Example:**
> ```javascript
> renderer.get("A").randomize(0,10);
> ```

_**setRowIndexes(name, value, position)**_
> Creates a visual representation of an index variable for rows in the matrix. The index variable will appear as a circle next to the row.
> To move the index to a different row, call this method again with the same name but a different value.
> * _name_ (string): The name of the index variable (e.g., "i", "j", "row1"). The name should be at most 3 characters long for proper display.
> * _value_ (number): The row index where the variable should be placed (-1 ≤ value ≤ number of rows).
> * _position_ (number, optional, default: -1): The position offset for handling multiple indexes at the same row.
> 
> **Example:**
> ```javascript
> renderer.get("A").setRowIndexes("i", 2);
> ```
_**setColIndexes(name, value, position)**_
> Creates a visual representation of an index variable for columns in the matrix. The index variable will appear as a circle above the column.
> To move the index to a different column, call this method again with the same name but a different value.
> * _name_ (string): The name of the index variable (e.g., "i", "j", "row1"). The name should be at most 3 characters long for proper display.
> * _value_ (number): The column index where the variable should be placed (-1 ≤ value ≤ number of cols).
> * _position_ (number, _optional_, default: -1): The position offset for handling multiple indexes at the same column.
> 
> **Example:**
> ```javascript
> renderer.get("A").setColIndexes("j", 0);
> ```

**_deleteIndexes(name)_**
> Removes a row or column index marker associated with the given name.
> * _name_ (string): The identifier of the index to be removed.
> 
> **Example:**
> ```javascript
> renderer.get("A").deleteIndexes("i");
> ```

_**deleteAllIndexes()**_
> Removes all row and column indexes from the matrix.
> 
> **Example:**
> ```javascript
> renderer.get("A").deleteAllIndexes();
> ```

_**setRowLoopMarkers(name, from, to, backward)**_
> Marks a looping operation for rows, indicating the start (from) and end (to) points.
> * _name_ (string): The identifier for the loop marker, the name of the index variable.
> * _from_ (number): The starting row index.
> * _to_ (number): The ending row index.
> * _backward_ (boolean, _optional_, default: false): If true, the loop runs backward instead of forward.
> 
> **Example:**
> ```javascript
> renderer.get("A").setRowLoopMarkers("i", 0, 2, true);
> ```

_**setColLoopMarkers(name, from, to, backward)**_
> Marks a looping operation for cols, indicating the start (from) and end (to) points.
> * _name_ (string): The identifier for the loop marker, the name of the index variable.
> * _from_ (number): The starting col index.
> * _to_ (number): The ending col index.
> * _backward_ (boolean, _optional_, default: false): If true, the loop runs backward instead of forward.
> 
> **Example:**
> ```javascript
> renderer.get("A").setCowLoopMarkers("j", 0, 3, true);
> ```

_**deleteLoopMarkers(name)**_
> **Removes** row and column loop markers for the given name.
> * _name_ (string): The name of the loop marker to remove.
> 
> **Example:**
> ```javascript
> renderer.get("A").deleteLoopMarkers("i");
> ```

_**setSize(width, height)**_
> Sets the **width** and **height** for all `MatrixElement` objects inside the matrix.
> * _width_ (number): The new width for all elements.
> * _height_ (number): The new height for all elements.
> 
> The method ensures that width and height remain within valid size constraints.
> 
> **Example:**
> ```javascript
> renderer.get("A").setSize(40, 40);
> ```

**_setMinValue(value)_**
> Sets the minimum allowed value for all elements in the matrix.
> * _value_ (number): The new minimum value for each matrix element.
> 
> **Example:**
> ```javascript
> renderer.get("A").setMinValue(0);
> ```
> This ensures that no matrix element can have a value **lower** than 0.

**_setMaxValue(value)_**
> Sets the maximum allowed value for all elements in the matrix.
> * _value_ (number): The new maximum value for each matrix element.
> 
> **Example:**
> ```javascript
> renderer.get("A").setMaxValue(100);
> ```
> This ensures that no matrix element can have a value **higher** than 100.



