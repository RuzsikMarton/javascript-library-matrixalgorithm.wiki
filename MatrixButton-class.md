
<img width="100" alt="Screenshot 2025-03-14 at 17 19 37" src="https://github.com/user-attachments/assets/95611e60-21a0-4613-b9ed-753551cbb00b" />

***
The `MatrixButton` class represents an **interactive button** that can be used within matrix-based visualizations. It allows users to trigger actions when clicked and provides **visual feedback** based on its state (enabled, disabled, or hovered).
***
### Constructor
**_MatrixButton(text, width, clickFcn)_**
> Creates a MatrixButton with a label, width, and an associated click function that executes when the button is pressed.
> * _text_ (string): The **label** displayed on the button.
> * _width_ (number): The **width** of the button (in pixels).
> * _clickFcn_ (function): A **callback function** executed when the button is clicked.
> 
> **Example:**
> ```javascript
> const button = new matrixvis.MatrixButton("Start", 100, () => {
>     console.log("Button clicked!");
> });
> button.x = 50;
> button.y = 400;
> renderer.add(button, "btn");
> ```
> This creates a button labeled “Start” with a width of 100 pixels, which logs "Button clicked!" when pressed.
### Properties
**_x_**
> Defines the **X coordinate** of the `MatrixButton` on the canvas. This determines the **horizontal position** of the button.
> 
> **Example:**
> ```javascript
> renderer.get("btn").x = 100;
> ```
**_y_**
> Defines the **Y coordinate** of the `MatrixButton` on the canvas. This determines the **vertical position** of the button.
> 
> **Example:**
> ```javascript
> renderer.get("btn").y = 300;
> ```
**_text_**
> Stores the **label** displayed on the button.
> 
> **Example:**
> ```javascript
> renderer.get("btn").text = "Click Me";
> ```
**_width_**
> Defines the **width** of the button in pixels. If set to 0, the button will not be visible on the canvas.
> 
> **Example:**
> ```javascript
> renderer.get("btn").width = 120;
> ```
**_y_**
> Defines the **height** of the button in pixels. The **default height is 28** pixels.
> 
> **Example:**
> ```javascript
> renderer.get("btn").height = 35;
> ```
**_enabled_**
> Determines whether the button is active and can be clicked.
> 
> **Example:**
> ```javascript
> renderer.get("btn").enabled = false;
> ```
> ```javascript
> renderer.get("btn").enabled = true;
> ```

> [!NOTE]
> * If _true_, the button is **clickable**.
> * If _false_, the button is **disabled** and appears in a **grayed-out** color.


