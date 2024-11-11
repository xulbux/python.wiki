<span id="xulbux"/>**$\color{#8085FF}\Huge\textsf{XulbuX}$**

-------------------------------------------------------------

**$\color{#8085FF}\textsf{XulbuX}$** is a library which includes a lot of really helpful classes, types and functions.<br>
For the libraries latest changes, see the [change log](https://github.com/XulbuX-dev/Python/blob/main/Libraries/XulbuX/CHANGELOG.md).


# Installation

Open a console and run the command.
```css
pip install XulbuX
```
This should install the latest version of the library, along with some other required libraries.<br>
To upgrade the library (*if there is a new release*) run the following command in your console:
```css
pip install --upgrade XulbuX
```


# Usage

This imports the full library under the alias `xx`, so it's classes, types and functions are accessible with `xx.Class.class_func()`, `xx.type()` and `xx.function()`:
```python
import XulbuX as xx
```
So you don't have to write `xx` in front of the library's types, you can import them directly (*e.g.* `rgba(255,0,0,.5)`):
```python
from XulbuX import rgba, hsla, hexa
```


# Modules

## Custom Types
### `rgba()`
This custom type can be used to initialize an RGBA color with an optional alpha channel:
```python
rgba(r:int, g:int, b:int, a:float = None)
```
The `rgba` type includes the following methods (*most support chaining*):
* ...


<br><br>

--------------------------------------------------------------
[View this library on PyPI](https://pypi.org/project/XulbuX/)