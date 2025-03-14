## Matrix-Based Algorithm Visualizations (matrixvis) JavaScript Library

Matrixvis is a JavaScript library designed for creating interactive algorithm visualizations using matrices. It provides an easy way to demonstrate how matrix-based algorithms work, making it ideal for teaching and learning purposes.

**Examples**

You can find example implementations in the examples folder of this project. These showcase how _matrixvis_ can be used to animate various matrix-based algorithms.

**Key Features:**

* **Automated Controls**: Every animation includes built-in controls such as Reset, Start/Stop, Previous Step, Next Step. The animation creator only needs to define the steps using JavaScript functions. Loops like do-while can be used for repeating steps.
* **Matrix Visualization**: The matrix elements are represented as colored cells, allowing users to modify values dynamically during animations.
* **Code Synchronization**: Source code or pseudocode can be displayed alongside the animation, with line highlighting as the animation progresses.
* **Index Display**: Matrix indexes are clearly labeled, making it easier to understand the algorithm’s flow.

**Classes in the library for creating animations:**

* [[CanvasRenderer|https://github.com/RuzsikMarton/javascript-library-matrixalgorithm/wiki/CanvasRenderer-class]] - The core rendering class. Each animation must have a CanvasRenderer, which is linked to an HTML <canvas> element. Everything visible in the animation is drawn on this CanvasRenderer, including matrices and controls. The control panel is automatically shown on the bottom of the CanvasRenderer. Other elements (Matrix, MatrixElement, MatrixButton, MatrixCode) need to be added to the Stage by the creator of the animation.
* [[MatrixElement|https://github.com/RuzsikMarton/javascript-library-matrixalgorithm/wiki/MatrixElement-class]] - Represents an individual element in a matrix. Each MatrixElement holds a numeric value and can be moved, copied, compared, or modified during animations. It can also be used as a standalone variable block outside a matrix.
* [Matrix](https://github.com/RuzsikMarton/javascript-library-matrixalgorithm/wiki/Matrix-class) - Represents a 2D matrix composed of multiple MatrixElement objects. Supports row and column indexes, loop markers, and dynamic size adjustments. Elements can be modifiable or static, and the matrix can be updated during animations.
* [MatrixCode](https://github.com/RuzsikMarton/javascript-library-matrixalgorithm/wiki/MatricCode-class) - Handles the display of source code or pseudocode within the animation. Supports highlighting specific lines, allowing step-by-step execution visualization.
* [MatrixButton](https://github.com/RuzsikMarton/javascript-library-matrixalgorithm/wiki/MatrixButton-class) - Represents a clickable button in the visualization. Can be enabled or disabled and executes a custom callback function when clicked.
