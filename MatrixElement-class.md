
<img width="100" alt="Screenshot 2025-03-14 at 17 16 27" src="https://github.com/user-attachments/assets/a9ad2ca6-8c00-48e3-ba20-df45a17ba195" />

***
The MatrixElement class represents an individual element that can be used **within a matrix** or as an **independent variable block**. MatrixElement objects can be modified, moved, copied, compared, and highlighted during animations, making them useful for representing both matrix elements and standalone variables in visualizations. For example:
```javascript
renderer.get("variable").value = 5;
renderer.get("variable").randomize(0,10);
renderer.get("variable").changeable = true;
renderer.get("variable").setYellowColor();
renderer.get("variable").changeable = false;
renderer.get("variable").setDefaultColor();
```
***
### Constructor
_**MatrixElement (name, value)**_
> Creates a basic `MatrixElement` with a name and an initial value. The variable created by this constructor is, by default, **not changeable** (changeable = false) and does **not display a label** (showLabel = false).
> * _name_ (string): The identifier for the element. Also, the visible name of the `MatrixElement` if showLabel is set to true.
> * _value_ (number): The initial numeric value of the variable.
> 
> **Example:**  
> ```javascript
> const element = new matrixvis.MatrixElement("a", 10);
> element.x = 100;
> element.y = 150;
> renderer.add(element, "a");
> ```
> This creates a `MatrixElement` named "a" with an initial value of 10. The element cannot be modified by the user, and its name will not be displayed.

> [!NOTE]
> Since changeable and showLabel are not provided in this constructor, they default to:
> * **_changeable_ = false** → The user **cannot** modify the element’s value.
> * **_showLabel_ = false** → The element’s name is **not displayed** above it.

_**MatrixElement (name, value, changeable)**_
> Creates a `MatrixElement` with a name, initial value, and an optional changeable property that determines whether the user can modify the element’s value. By default, the element’s label is not displayed (showLabel = false).
> * _name_ (string): The identifier for the element. Also, the visible name of the `MatrixElement` if showLabel is set to true.
> * _value_ (number): The initial numeric value of the variable.
> * _changeable_ (boolean, optional, default: false): If true, the element’s value can be modified by the users. To set the changeability later, we can set the changeable property of the **MatrixElement** to false/true.
> 
> **Example:**   
> ```javascript
> const element = new matrixvis.MatrixElement("b", 20, true);
> element.x = 100;
> element.y = 150;
> renderer.add(element, "b");
> ```
> This creates a `MatrixElement` named "b" with an initial value of 20. The element can be modified by the user, but its name will not be displayed.

> [!NOTE]
> Since showLabel is not provided in this constructor, it defaults to:
> * **_showLabel_ = false** → The element’s name is **not displayed** above it.


**_MatrixElement(name, value, changeable, showLabel)_**
> Creates a `MatrixElement` with a name, initial value, and optional properties to determine whether the element’s value can be modified and whether its label should be displayed.
> * _name_ (string): The identifier for the element. Also, the visible name of the `MatrixElement` if showLabel is set to true.
> * _value_ (number): The initial numeric value of the variable.
> * _changeable_ (boolean, optional, default: false): If true, the element’s value can be modified by the users. To set the changeability later, we can set the changeable property of the `MatrixElement` to false/true.
> * _showLabel_ (boolean, optional, default: false): If true, the element’s name is displayed above it.
> 
> **Example:**   
> ```javascript
> const element = new matrixvis.MatrixElement("c", 30, true, true);
> element.x = 100;
> element.y = 150;
> renderer.add(element, "c");
> ```
> This creates a MatrixElement named "c" with an initial value of 30. The element can be modified by the user, and its name will be displayed above it.

### Properties
**_x_**
> Defines the **X coordinate** of the `MatrixElement` on the canvas. The element is **centered** around this point. In the image above, this position is marked by a red cross, indicating the exact horizontal placement of the element.
> 
> **Example:**
> ```javascript
> renderer.get("A").x = 100;
> ```

**_y_**
> Defines the **Y coordinate** of the `MatrixElement` on the canvas. The element is **centered** around this point. Like x, its position is marked by a red cross in the image above, showing the exact vertical placement of the element.
> 
> **Example:**
> ```javascript
> renderer.get("a").y = 150;
> ```

**_value_**
> Stores the **numeric value** of the `MatrixElement`. This value must be within the range of minValue and maxValue: **minValue <= value <= maxValue**. If a value outside this range is assigned, it is automatically **clamped** to the nearest valid value.
> 
> **Example:**
> ```javascript
> renderer.get("a").value = 10;
> ```

**_minValue_**
> Defines the **minimum value** that the `MatrixElement` can hold. If the element is **changeable**, this is the lowest value a user can assign.
> 
> **Example:**
> ```javascript
> renderer.get("a").minValue = 0;
> ```

**_maxValue_**
> Defines the **maximum value** that the `MatrixElement` can hold. If the element is **changeable**, this is the highest value a user can assign.
> 
> **Example:**
> ```javascript
> renderer.get("a").maxValue = 75;
> ```

**_changeable_**
> Determines whether the **user can modify** the element’s value. If true, users can interact with the element (e.g., changing it’s value or modifying it). This property automatically becomes false after **compare, copy, move, **swap, or **sum** animations. If you want the `MatrixElement` to remain changeable after these animations, you must **set it to true manually** in the next step function.
> 
> **Example:**
> ```javascript
> renderer.get("a").changeable = true;
> ```

**_showLabel_**
> Determines whether the variables name **is displayed above** the element . If true, the name becomes visible to users.
> 
> **Example:**
> ```javascript
> renderer.get("a").showLabel = true;
> ```

**_width_**
> Defines the width of the MatrixElement.
> 
> **Example:**
> ```javascript
> renderer.get("a").width = 40;
> ```

**_height_**
> Defines the height of the MatrixElement.
> 
> **Example:**
> ```javascript
> renderer.get("a").height = 40;
> ```
### Methods
**_randomize(min, max)_**
> Assigns a **random value** between min and max. If no values are provided, it defaults to the **predefined range** (minValue to maxValue).
> * _min_: the minimum of the random value.
> * _max_: the maximum of the random value.
> 
> **Example:**
> ```javascript
> renderer.get("a").randomize(1, 50);
> ```

> [!IMPORTANT]
> **_min_** - must be: min >= minValue.
> 
> **_max_** - must be: max <= maxValue.

_**setSize(width, height)**_
> Sets the width and height of the matrix element. If the provided values are outside the allowed range, they will be adjusted accordingly.
> * _width_: the new width of the rectangle of the `MatrixElement`.
> * _height_: the new height of the rectangle of the `MatrixElement`.
> 
> **Example:**
> ```javascript
> renderer.get("a").setSize(40, 40);
> ```

_**updateValue(value)**_
> Changes the value of the `MatrixElement` variable.
> * _value_: the value (number inside the rectangle) of the variable.
> 
> **Example:**
> ```javascript
> renderer.get("a").updateValue(18);
> ```

**_setDefaultColor()_**
> Restores **default color** of the rectangle of the `MatrixElement` object. This might be useful after some operations, when the color of the rectangle was changed.
> 
> **Example:**
> ```javascript
> renderer.get("a").setDefaultColor();
> ```

**_setGreenColor()_**
> Sets the color of the rectangle of the `MatrixElement` object to **green**. Can be useful when an element successfully completes an operation.
> 
> **Example:**
> ```javascript
> renderer.get("a").setGreenColor();
> ```

**_setOrangeColor()_**
> Sets the color of the rectangle of the `MatrixElement` object to **orange**. This method is useful for highlighting either a specific element in the matrix or even a variable.
> 
> **Example:**
> ```javascript
> renderer.get("a").setOrangeColor();
> ```





