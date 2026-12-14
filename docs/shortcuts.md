# Keyboard Shortcuts — DOT Pixel & Icon Editor

Complete reference for all keyboard and mouse shortcuts implemented in **DOT** (compatible with Windows/Linux `Ctrl` and macOS `Cmd`, as well as Wacom Touch Ring / ExpressKeys).

> **Note:** Single-key shortcuts (tools, colors, opacity, `[` / `]`) are automatically disabled while typing in a text field (e.g., layer renaming, script console, or the Text tool).

---

## 1. File & Workspace Tabs

| Shortcut | Action |
| :--- | :--- |
| `Ctrl + N` / `Cmd + N` | Open the **New Project** dialog |
| `Ctrl + O` / `Cmd + O` | Open a `.dots` or `.ico` file in a new tab |
| `Ctrl + S` / `Cmd + S` | Save the current document |
| `Ctrl + Shift + S` / `Cmd + Shift + S` | **Save As...** |
| `Ctrl + P` / `Cmd + P` | Print the current canvas |
| `Ctrl + Tab` / `Cmd + Tab` | Switch to the next open project tab |
| `Ctrl + W` / `Cmd + W` | Close the active project tab |

---

## 2. Edit & Selection

| Shortcut | Action |
| :--- | :--- |
| `Ctrl + Z` / `Cmd + Z` | **Undo** the last action |
| `Ctrl + Y` or `Ctrl + Shift + Z` | **Redo** the undone action |
| `Ctrl + X` / `Cmd + X` | **Cut** the current selection to the clipboard |
| `Ctrl + C` / `Cmd + C` | **Copy** the current selection to the clipboard |
| `Ctrl + V` / `Cmd + V` | **Paste** from the clipboard |
| `Ctrl + A` / `Cmd + A` | **Select All** (selects the entire canvas) |
| `Ctrl + D` / `Cmd + D` | **Deselect** (clears the active selection) |
| `Escape` | Deselect active selection (when no dialog or Transform mode is active) |
| `Delete` | Clear pixels inside the active selection |
| `Ctrl + T` / `Cmd + T` | Enter **Free Transform** mode on the current selection |

---

## 3. Tools (Photoshop-style)

| Key | Tool / Mode |
| :--- | :--- |
| `B` | **Brush** |
| `N` | **Pencil** (pixel-perfect) |
| `E` | **Eraser** |
| `G` | **Fill / Bucket** |
| `I` | **Eyedropper** |
| `M` | **Marquee Select** (Rectangular selection) |
| `V` | **Select / Move** (Rectangular selection) |
| `L` | **Lasso** (Freehand selection) |
| `T` | **Text** (Pixel text placement) |
| `Q` or `\` | Toggle **Quick Mask** (automatically adds a mask to the active layer if none exists) |

---

## 4. Colors & Brush Properties

| Shortcut | Action |
| :--- | :--- |
| `X` | Swap **Primary ↔ Secondary** colors |
| `D` | Reset colors to **Black** (`#000000`) / **White** (`#FFFFFF`) |
| `[` (or `{`) | Decrease active tool size (`Pencil`, `Brush`, `Eraser`) |
| `]` (or `}`) | Increase active tool size (`Pencil`, `Brush`, `Eraser`) |
| `Shift + [` | Decrease brush *Hardness* or *Dither* / *Shade* intensity by 10%; for *Eraser*, toggle *Circle ↔ Square* shape |
| `Shift + ]` | Increase brush *Hardness* or *Dither* / *Shade* intensity by 10%; for *Eraser*, toggle *Circle ↔ Square* shape |
| `1` – `9` | Set brush opacity to `10%` – `90%` (`1` = 10%, `5` = 50%, `9` = 90%) |
| `0` | Set brush opacity to `100%` |

---

## 5. Image Adjustments

| Shortcut | Dialog / Effect |
| :--- | :--- |
| `Ctrl + L` / `Cmd + L` | **Levels** |
| `Ctrl + U` / `Cmd + U` | **Hue / Saturation / Lightness** (HSL) |
| `Ctrl + M` / `Cmd + M` | **Curves** |
| `Ctrl + B` / `Cmd + B` | **Color Balance** |
| `Ctrl + Shift + B` | **Brightness / Contrast** |
| `Ctrl + I` / `Cmd + I` | **Invert** colors |
| `Ctrl + Shift + U` | **Desaturate** (convert to grayscale) |

---

## 6. Navigation & Zoom (Canvas & Wacom Touch Ring)

| Shortcut / Action | Effect |
| :--- | :--- |
| `Ctrl + +` (or `Ctrl + =`) | **Zoom In** (+25%) |
| `Ctrl + -` | **Zoom Out** (-20%) |
| `Ctrl + 0` | Reset zoom to `12x` |
| `Mouse Wheel` (over canvas) | Smooth zoom centered on the cursor position |
| `Space + Left Click (Drag)` | **Pan** across the canvas |
| `Middle Click (Drag)` | **Pan** across the canvas |

---

## 7. Canvas Modifiers (Mouse + Keyboard)

| Combination | Context & Effect |
| :--- | :--- |
| `Shift + Drag` | Snap angle to `45°` increments (**Gradient**) or constrain `1:1` aspect ratio (shapes / transforms) |
| `Alt + Click / Drag` (*Brush*) | Invert the active brush mode effect: **Shade** (lighten ↔ darken), **Dither** (invert Bayer mask), **Pinch ↔ Inflate**, **Twirl** (reverse direction) |
| `Enter` (in *Transform*) | Commit the current transformation to the layer |
| `Escape` (in *Transform* / *Gradient* / *Shapes*) | Cancel the current operation without modifying pixels |