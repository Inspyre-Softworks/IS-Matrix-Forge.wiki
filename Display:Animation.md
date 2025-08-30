# Animation


| ***Module** | `Animation`                       |
|--------|-----------------------------------|
| **File**   | `led_matrix/display/animation.py` |


---

## Description

`Animation` manages a sequence of frames (or scenes) with timing and playback control. It handles frame ordering, easing between keyframes, looping, and events.

---

## Class Variables / Constants

* `fps`
* `loop`
* `ping_pong`
* (other playback defaults)

---

## Properties

* (Detected via code — may include timeline or current frame info)

---

## Methods

* `__init__()`
* `add_frame()`
* `add_keyframe()`
* `insert_at()`
* `map()`
* `compile()`
* `play()`
* `pause()`
* `resume()`
* `stop()`

---

## Example Usage

```python
from is_matrix_forge.led_matrix.display.animation import Animation
from is_matrix_forge.led_matrix.display.frame import Frame

frame1 = Frame.blank()
frame2 = frame1.with_pixel(2, 2, 255)

anim = Animation(fps=30, loop=True)
anim.add_frame(frame1)
anim.add_frame(frame2)

anim.play(driver)
```
