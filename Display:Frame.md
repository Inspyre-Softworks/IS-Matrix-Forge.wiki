# Frame

**Class:** `Frame`
**Module:** `led_matrix/display/frame.py`

---

## Description

Represents a single grid snapshot of the LED matrix. A `Frame` is the atomic unit of drawing — a single still image that can be displayed, transformed, or composed with others.

---

## Class Variables / Constants

* (From source, see code — typically stores defaults and dimension checks)

---

## Properties

* (Detected via `@property` decorators — fill in from code if necessary)

---

## Methods

* `__init__()`
* `from_matrix()`
* `blank()`
* `with_pixel()`
* `map()`
* `crop()`
* `paste()`
* `rotate()`
* `flip()`
* `render()`

---

## Example Usage

```python
from is_matrix_forge.led_matrix.display.frame import Frame

# Create a blank frame, set a pixel, and render
frame = Frame.blank(value=0)
frame2 = frame.with_pixel(1, 1, 255)
frame2.render(driver)
```
