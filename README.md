# Mickey Mouse Turtle Drawing 🐭

A pure-Python script that draws a detailed, shaded **Mickey Mouse** using only the standard-library `turtle` module — no external packages, no image files, no internet access required.

---

## ✨ Overview

This script renders Mickey Mouse in two layered passes:

1. **Pencil outline pass** — draws the black pencil outline of every body part, top to bottom.
2. **Colour-fill pass** — fills each part with thousands of small coloured shapes to reproduce the shading and colours of the reference image.

The drawing data is embedded directly in the script as compressed strings (`PENCIL_DATA` and `COLOUR_DATA`), so the file is completely self-contained.

---

![Uploading mickey_dong_exact_final_preview.png…]()


## 🎨 Features

- **No installation needed** — uses only Python's built-in `turtle`, `math`, `base64`, `zlib`, `json`, and `time` modules.
- **No image assets** — all geometry is encoded inside the `.py` file.
- **Exact colour reproduction** — ~27,768 individual colour shapes reproduce the reference image including full shading.
- **Modular structure** — one function per body part, in a "dong" drawing style:
  - `ears()`
  - `head_face()`
  - `eyes()`
  - `nose()`
  - `mouth()`
  - `body_arms()`
  - `shorts()`
  - `gloves()`
  - `tail()`
  - `legs()`
  - `shoes()`
- **Helper drawing primitives**:
  - `my_goto(x, y)` — move without drawing a trail.
  - `ellipse(cx, cy, rx, ry, tilt, steps)` — draw rotated ellipses.
  - `thick_line(x1, y1, x2, y2, width, color)` — draw thick limb strokes.

---

## ▶️ How to Run

```bash
python draw_mickey_mouse_dong_exact.py
```

- Requires **Python 3.x** (any version that ships with `turtle` — i.e., practically all standard installs).
- Works on Windows, macOS, and Linux with Tk installed (Tk is bundled with the official Python installers on Windows/macOS).
- On headless Linux systems, you may need `python3-tk` / `tk` installed.

---

## ⏱️ Performance

| Metric | Value |
|---|---|
| Total colour shapes | **27,768** |
| Approx. draw time | **~55 seconds** |
| Pencil outline pass | first |
| Colour fill pass | second |

> Note: The exact runtime depends on your machine and the turtle window's animation speed.

---

## 🗂️ File Structure

```
draw_mickey_mouse_dong_exact.py
├── Imports               (base64, json, math, time, zlib, turtle)
├── my_goto()             — trail-less move
├── ellipse()             — rotated ellipse primitive
├── thick_line()          — thick stroke primitive
├── PENCIL_DATA           — compressed outline geometry
├── COLOUR_DATA           — compressed colour-shape geometry
└── Drawing functions     — ears(), head_face(), eyes(), nose(),
                            mouth(), body_arms(), shorts(), gloves(),
                            tail(), legs(), shoes()
```

---

## 🔍 Data Format (Brief)

- **`PENCIL_DATA`** — a base64 + zlib-compressed string that decodes into a list of line segments: `[[x, y], [x, y], ...]` for each stroke of the pencil outline.
- **`COLOUR_DATA`** — a base64 + zlib-compressed string that decodes into a palette plus a list of colour shapes encoded as `[x, y, width, colour_index]`.

Both datasets are traced from the reference image to guarantee that the final output matches the original picture exactly.

---

## 🧠 How It Works

1. The script decompresses `PENCIL_DATA` and draws every outline stroke first, from top to bottom.
2. It then decompresses `COLOUR_DATA` and fills each body part with small coloured shapes in the correct z-order.
3. The `turtle` canvas is updated at the end so the finished Mickey Mouse remains visible on screen.

---

## 🛠️ Customisation Tips

- **Change drawing speed** — adjust the turtle's animation speed or call `speed(0)` for instant drawing.
- **Save the output** — add `turtle.getcanvas().postscript(file="mickey.ps")` at the end to export a PostScript file, then convert it to PNG/SVG with tools like Ghostscript or Inkscape.
- **Keep the window open** — the script should end with `turtle.done()` (or `mainloop()`) so the canvas stays visible after drawing completes.

---

## 📄 License

Free to use, modify, and share. The drawing data is derived from a reference image; please respect the original character's copyright when redistributing.

---

## 🙌 Credits

- Original "dong" drawing style and structure.
- Adapted for Mickey Mouse with exact colour reproduction.

---

## ⚠️ Troubleshooting

| Problem | Solution |
|---|---|
| `ModuleNotFoundError: No module named 'turtle'` | Install Tk support: `sudo apt install python3-tk` (Linux) |
| Window opens but nothing draws | Ensure `tracer(0)` / `update()` handling is correct; check the console for errors |
| Drawing is very slow | Set `speed(0)` and/or `tracer(0)` before drawing, then call `update()` at the end |
| Window closes immediately | Make sure `turtle.done()` is called at the end of the script |
