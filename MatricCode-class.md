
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
> const codeBlock = new matrixvis.MatrixCode(codeLines);
> ```
> This creates a `MatrixCode` object containing five lines of JavaScript code.

> [!NOTE]
> Instead of defining codeLines separately, you can assign the array directly when creating the object:
> ```javascript
> const codeBlock = new matrixvis.MatrixCode([
>     "for (let i = 0; i < n; i++) {",
>     "    for (let j = 0; j < m; j++) {",
>     "        matrix[i][j] = i + j;",
>     "    }",
>     "}"
> ]);
> ```

### Properties
_**x**_

_**y**_

**_code_**

**_selected_**

