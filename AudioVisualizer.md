## Overview
The **`AudioVisualizer`** provides a real-time bar graph visualizer driven by either the microphone or an audio file. It maps amplitude to vertical bar heights across the LED matrix.

---

## Features
- Real-time input via `sounddevice`.  
- File playback via `soundfile` (optional).  
- Adjustable sample rate and chunk size.  
- Automatically scales amplitude to matrix height.  
- Supports multiple controllers simultaneously.  

---

## Usage
```python
from is_matrix_forge.led_matrix.display.animations import AudioVisualizer

visualizer = AudioVisualizer([controller], sample_rate=44100, chunk_size=1024)
visualizer.start()

# Run until user stops
...
visualizer.stop()
```

---

## Design
- Internally runs in its own thread.  
- Microphone callback processes chunks in real time.  
- Optional file playback loop (`loop_file=True`).  
- Generates `Frame` objects dynamically and draws them to controllers.  

---

## Dependencies
- `numpy` (required)  
- `sounddevice` (optional – microphone input)  
- `soundfile` (optional – file playback)  
