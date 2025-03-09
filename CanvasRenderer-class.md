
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
> * **id**: A string that uniquely identifies the object on the canvas. The ID is used for referencing the object later using `CanvasRenderer.get`.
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
> Retrieves an object from the canvas by it's **ID**.
> * **id**: The ID of the object to retrieve.
> 
> Example:
> ```javascript
> renderer.get("element").value = 10;
> ```

> [!NOTE]
> The ID was set when we added the object to the stage.

**_setSteps(stepFunctions)_**
> Defines the sequence and repetition of animation steps.
> * **stepFunctions**: An array containing **JavaScript functions** representing animation steps.
> 
> To **repeat** a sequence of steps, the steps to be repeated must be **grouped into an array** inside the stepFunctions array. After this group, a **condition function** should be added instead of a regular step function. This **condition function** should return true as long as the looped steps need to continue executing.
> Example:
> ```javascript
> renderer.setSteps([
>     step1,
>     step2,
>     [
>         step3,
>         step4
>     ], conditionFunction1
> ]);
> ```
> 
> In this example:
> * `step1` and `step2` are executed first.
> * Then, `step3` and `step4` are executed **repeatedly** as long as `conditionFunction1` returns true.
> 
> It is possible to nest repeated steps inside another loop. In this case, a new array containing the inner steps and their corresponding condition function must be placed inside the outer loop.
> Example:
> ```javascript
> renderer.setSteps([
>     step1,
>     step2,
>     [
>         step3,
>         step4,
>         [
>             step5, 
>             step6
>         ], conditionFunction2
>     ], conditionFunction1
> ]);
> ```
> A step function example:
> ```javascript
> const step1 = function () { 
>     renderer.copy(renderer.get("element1"), renderer.get("element2")); 
> };
> ```
> This function copies one elements "element1" to "element2", then the animation proceeds based on its return value.

> [!IMPORTANT]
> It is **important** to consider the return values of these step functions, as they determine how the animation progresses when using the ► (SingleNextStep) and ►► (NextStep) buttons:
> 1. If a **step function does not return anything** (or returns a negative value), the animation **pauses** after executing that function.
> 2. If a **step function returns 0**, the animation **automatically proceeds to the next step** once the current step is completed.
> 3. If a **step function returns a positive number (>0)**, the animation **waits** for the specified number of milliseconds before continuing defined by the return value when using the ►► (NextStep) button. However, when using the ► (SingleNextStep) button, it stops immediately after execution.

> [!CAUTION]
> * All variables used in the condition functions (e.g., loop counters) must be stored in the vars property of CanvasRenderer.
> * If variables are stored elsewhere, the backward navigation buttons (◄◄,◄) will not function correctly.
> This structure ensures precise control over the animation flow, allowing for both sequential and looped steps in algorithm visualizations.

**_compare(obj1, ibj2)_**
> Starts a **comparison** animation between two objects, where obj1 and the obj2 will be compared.
> * **obj1** and **obj2** must be `MatrixElement` instances.
> 
> Example:  
> The following code compares two `MatrixElement` objects.
> ```javascript
> renderer.compare(renderer.get("element1"), renderer.get("element2"));
> ```
> The following code compares two `MatrixElement` objects within a `Matrix` object.
> ```javascript
> renderer.compare(renderer.get("matrix").elements[0][0], renderer.get("matrix").elements[0][1]);

**_copy(obj1, obj2)_**



