
***
The MatrixElement class represents an individual element that can be used **within a matrix** or as an **independent variable block**. MatrixElement objects can be modified, moved, copied, compared, and highlighted during animations, making them useful for representing both matrix elements and standalone variables in visualizations. For example:
```javascript
```
***
### Constructor
_**MatrixElement (name, value)**_
> Creates a basic `MatrixElement` with a name and an initial value. The variable created by this constructor is, by default, **not changeable** (changeable = false) and does **not display a label** (showLabel = false).
> * **name** (string): The identifier for the element. Also, the visible name of the `MatrixElement` if showLabel is set to true.
> * **value** (number): The initial numeric value of the variable.
> 
> **Example:**  
> ```javascript
> var element = new matrixvis.MatrixElement("a", 10);
> element.x = 100;
> element.y = 150;
> renderer.add(element, "a");
> ```
> This creates a `MatrixElement` named "a" with an initial value of 10. The element cannot be modified by the user, and its name will not be displayed.

> [!NOTE]
> Since changeable and showLabel are not provided in this constructor, they default to:
> * **changeable = false** → The user **cannot** modify the element’s value.
> * **showLabel = false** → The element’s name is **not displayed** above it.

_**MatrixElement (name, value, changeable)**_
> Creates a `MatrixElement` with a name, initial value, and an optional changeable property that determines whether the user can modify the element’s value. By default, the element’s label is not displayed (showLabel = false).
> * **name** (string): The identifier for the element. Also, the visible name of the `MatrixElement` if showLabel is set to true.
> * **value** (number): The initial numeric value of the variable.
> **changeable** (boolean, optional, default: false): If true, the element’s value can be modified by the users. To set the changeability later, we can set the changeable property of the **MatrixElement** to false/true.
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
> * **showLabel = false** → The element’s name is **not displayed** above it.


**_MatrixElement(name, value, changeable, showLabel)_**
> Creates a `MatrixElement` with a name, initial value, and optional properties to determine whether the element’s value can be modified and whether its label should be displayed.
> * **name** (string): The identifier for the element. Also, the visible name of the `MatrixElement` if showLabel is set to true.
> * **value** (number): The initial numeric value of the variable.
> **changeable** (boolean, optional, default: false): If true, the element’s value can be modified by the users. To set the changeability later, we can set the changeable property of the `MatrixElement` to false/true.
> showLabel (boolean, optional, default: false): If true, the element’s name is displayed above it.
> 
> **Example:**   
> ```javascript
> const element = new matrixvis.MatrixElement("c", 25, true, true);
> element.x = 100;
> element.y = 150;
> renderer.add(element, "c");
> ```
> This creates a MatrixElement named "c" with an initial value of 30. The element can be modified by the user, and its name will be displayed above it.