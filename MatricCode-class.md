
<img width="265" alt="Screenshot 2025-03-14 at 17 18 22" src="https://github.com/user-attachments/assets/70ba122b-5147-4034-a9eb-d2e18b233786" />

***

The `MatrixCode` class is used to **display and highlight lines of code** alongside matrix-based algorithm visualizations. It allows for **syntax highlighting** and step-by-step execution visualization by selecting specific lines of code.

***
### Constructor
_**MatrixCode(code)**_
> Creates a `MatrixCode` object that stores an array of code lines. It can be used to show the **source code** or **pseudocode** of the algorithm next to the animation. Is also supports **line selection for highlighting.**
> * _code_ (array of strings): A list of code lines to be displayed.
> **Example:**
> ```javascript
> const codeLines = [
>     "for (let i = 0; i < n; i++) {",
>     "    for (let j = 0; j < m; j++) {",
>     "        matrix[i][j] = i + j;",
>     "    }",
>     "}"
> ];
> const code = new matrixvis.MatrixCode(codeLines);
> ```
> This creates a `MatrixCode` object containing five lines of JavaScript code.

> [!NOTE]
> Instead of defining codeLines separately, you can assign the array directly when creating the object:
> ```javascript
> const code = new matrixvis.MatrixCode([
>     "for (let i = 0; i < n; i++) {",
>     "    for (let j = 0; j < m; j++) {",
>     "        matrix[i][j] = i + j;",
>     "    }",
>     "}"
> ]);
> ```

### Properties
_**x**_
> Defines the X coordinate of the `MatrixCode` on the canvas. Registration point is marked by the red cross in the image above.
> 
> **Example:**
> ```javascript
> renderer.get("code").x = 400;
> ```

_**y**_
> Defines the Y coordinate of the `MatrixCode` on the canvas. Registration point is marked by the red cross in the image above.
> 
> **Example:**
> ```javascript
> renderer.get("code").y = 100;
> ```

**_code_**
> Stores an **array** of source code or pseudocode lines to be displayed. The lines are indexed from 0.
> 
> **Example:**
> ```javascript
> renderer.get("code").code[1] = "    for (let j = 0; j < m; j++) {";
> ```

**_selected_**
> Stores an **array of indexes** representing the currently highlighted lines.  If this property is an **empty array ([])**, no lines will be highlighted.
> 
> **Example:**
> ```javascript
> renderer.get("code").selected = [1];
> ```
> If _selected_ = [1, 3], then lines 2 and 4 will be highlighted.
