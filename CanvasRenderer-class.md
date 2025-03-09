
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
**__**