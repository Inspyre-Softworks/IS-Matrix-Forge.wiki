## Overview
The **`Animation`** class represents a sequence of frames (`Frame` objects) with playback controls. It’s the backbone of the animations system, responsible for loading, sequencing, looping, and rendering frames to one or more LED matrix devices.

---

## Features
- Load animations from:
  - `Frame` objects
  - JSON files
  - Raw grids  
- Control playback: `play`, `pause`, `resume`, `rewind`, `next_frame`, `previous_frame`.  
- Thread-safe mode with optional **breathing effect** when paused.  
- Works with both:
  - `ListPortInfo` USB device descriptors
  - `LEDMatrixController` instances  

---

## Key Methods
- **`play(devices, skip_clear_screen)`**:<br></br>
    Play from current cursor. Supports looping.  

- **`pause()` / `resume()`**: <br></br>
    Temporarily halt or continue playback.  

- **`rewind(pos=0)`**: <br></br>
    Reset cursor to start or a specific frame.  

- **`set_all_frame_durations(duration)`**: <br></br>
    Override all frame durations.  

- **`from_file(path)`**: <br></br>
    Load frames from a JSON file (raw grids or frame dicts).  

---

## Properties
- `frames`: List of `Frame` objects.  
- `cursor`: Current position in sequence.  
- `loop`: Whether the animation repeats.  
- `is_playing`: Playback state.  
- `is_thread_safe`: Whether threading is enabled.  

---

## Example
```python
from is_matrix_forge.led_matrix.display.animations import Animation

anim = Animation.from_file("patterns.json", loop=True)
anim.play(devices=[controller])
```
