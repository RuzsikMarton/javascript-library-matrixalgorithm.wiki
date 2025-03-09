
***

### Constructor
**_CanvasRenderer (canvasId)_**
> Before creating any other objects, we must initialize a CanvasRenderer instance. Other matrix elements will later be added to this CanvasRenderer.
> * canvasId: The ID of the HTML <canvas> element where the visualization will be drawn.
> 
> **Example:**
> 
> ```javascript 
> const renderer = new matrixvis.CanvasRenderer("myCanvas");
> ```
> Where "myCanvas" is the ID of the HTML <canvas> element.
> ```html
> <canvas id="myCanvas" width="700" height="500"></canvas>
> ```

***

### Properties
**_vars_**
> Stores variables that control the animation (e.g., loop index variables). These should be stored here to ensure that the back buttons (◄◄, ◄) work properly.
> 
> Example: 
> ```javascript
> renderer.vars.i = 0;   
> renderer.vars.j = 0;
> ```
**_fps_**
> Defines the frame rate (frames per second) of the animation. The default value is **30 FPS**.
> 
> Example:
> ```javascript
> renderer.fps = 60;
> ```

***

### Methods
**_add(matrixData, id)_**
> Adds a **matrix element** (MatrixElement, Matrix, etc.) to the canvas. Before adding an object, it must be created using the respective constructor.
> * **matrixData**: A _matrixvis_ object (MatrixElement, Matrix, etc.).
> * **id**: A string that uniquely identifies the object on the canvas. The ID is used for referencing the object later using CanvasRenderer.get.
> 
> Example:
> ```javascript
> const element = new matrixvis.MatrixElement("element", 5, true, true);
> element.x = 50;
> element.y = 75;
> renderer.add(element, "element1");
> ```

> [!CAUTION]
> Every object's ID on the renderer must be different.

**_get(id)_**
> Retrieves an object from the canvas by its **ID**.
> * **id**: The ID of the object to retrieve.
> 
> Example:
> ```javascript
> renderer.get(element).value = 10;
> ```

> [!NOTE]
> The ID was set when we added the object to the stage.

**_setSteps(stepFunctions)_**
> Defines the sequence and repetition of animation steps.
> * **stepFunctions**: An array containing **JavaScript functions** representing animation steps.
