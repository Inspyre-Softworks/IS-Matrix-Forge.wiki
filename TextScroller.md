## Overview
The **`TextScroller`** class generates animations that scroll text across the LED matrix. It supports **horizontal** and **vertical** directions, ensuring text fits within matrix dimensions.

---

## Configuration
TextScroller uses the immutable **`TextScrollerConfig`** dataclass:

```python
@dataclass(frozen=True)
class TextScrollerConfig:
    text: str
    font_map: Dict[str, List[List[int]]]
    spacing: int = 1
    frame_duration: float = 0.05
    wrap: bool = False
    direction: str = "horizontal"
```

**Parameters:**
- `text` – Message to scroll.  
- `font_map` – Mapping of characters → grids.  
- `spacing` – Columns/rows between letters.  
- `frame_duration` – Playback time per frame.  
- `direction` – `"horizontal"`, `"vertical_up"`, `"vertical_down"`.  

---

## Usage
```python
# First, set up a config for passing to the scroller;
config = TextScrollerConfig(
    text="HELLO WORLD",
    font_map=FONT_MAP,
    direction="horizontal",
    frame_duration=0.05
)

# Instantiate your scroller with the newly created config;
scroller = TextScroller(config)

# Create an `Animation` that shows the scrolling text;
anim = scroller.generate_animation()

# Play newly created animation at designated frame-rate;
anim.play()
```

---

## Features
- **Horizontal scrolling**: <br></br>
    Concatenates glyphs into a long strip and pans across.  

- **Vertical scrolling**: <br></br>
    Moves glyphs upward or downward, centered on screen.  

- **Wrap mode**: <br></br>
    (_horizontal only_) For continuous text flow.  

- **Validation**: <br></br>
    To ensure font height ≤ matrix height.  
