## 1. Canvas & Context Setup

```jsx
const hero = document.getElementById("hero");
const canvas = document.getElementById("bwLayer");
const ctx = canvas.getContext("2d");

```

- `hero` references the main hero section container.
- `canvas` references the `<canvas>` element that will hold the grayscale overlay.
- `ctx` is the 2D rendering context used to draw on the canvas.

---

## 2. Responsive Canvas & Initial Render

```jsx
function resize() {
  const rect = hero.getBoundingClientRect();
  const dpr = window.devicePixelRatio || 1;

  canvas.width = rect.width * dpr;
  canvas.height = rect.height * dpr;
  canvas.style.width = rect.width + "px";
  canvas.style.height = rect.height + "px";

  ctx.setTransform(dpr, 0, 0, dpr, 0, 0);

```

### What this does:

- `getBoundingClientRect()` retrieves the current size of the `.hero` section in CSS pixels.
- `devicePixelRatio` is used to scale the canvas resolution for high-DPI (Retina) displays.
- The **internal canvas resolution** (`canvas.width`, `canvas.height`) is multiplied by `dpr` for sharp rendering.
- The **CSS size** (`style.width`, `style.height`) matches the actual hero dimensions.
- `ctx.setTransform(dpr, 0, 0, dpr, 0, 0)` ensures that drawing operations work in CSS-pixel coordinates while the underlying bitmap stays high resolution.

---

## 3. Drawing the Grayscale Overlay

```jsx
  ctx.filter = "grayscale(1)";
  ctx.globalCompositeOperation = "source-over";
  ctx.drawImage(bg, 0, 0, rect.width, rect.height);

  ctx.globalCompositeOperation = "destination-out";
}

```

### Steps:

1. `ctx.filter = "grayscale(1)"`
    
    Applies a grayscale filter to anything drawn from now on.
    
2. `ctx.globalCompositeOperation = "source-over"`
    
    Sets the standard blending mode – new content is drawn on top of existing content.
    
3. `ctx.drawImage(bg, 0, 0, rect.width, rect.height)`
    
    Draws the background image (`bg`) onto the canvas, scaled to fill the hero area, in grayscale (due to the filter).
    
4. `ctx.globalCompositeOperation = "destination-out"`
    
    **Key part**: This changes the compositing mode so that any subsequent drawing will *erase* pixels from the existing content instead of adding color.
    
    - In `destination-out`, the alpha of the source (brush strokes) is used to **cut out** from the existing destination (the grayscale image).
    - This is what creates the “reveal” effect: erasing parts of the grayscale overlay so the underlying full-color background (in `::before`) becomes visible.

---

## 4. Image Loading & Initial Resize

```jsx
let bg = new Image();
bg.src = "https://i.pinimg.com/1200x/22/1a/70/221a70c4eabf4cd380d7df096d0a40bf.jpg";
bg.onload = () => resize();
window.addEventListener("resize", resize);

```

- `bg` is the image object used as the grayscale overlay source.
- Once the image is loaded (`onload`), `resize()` is called to:
    - Set up the canvas dimensions.
    - Draw the initial grayscale version of the image.
- A `resize` event listener ensures the canvas is recalculated and redrawn whenever the viewport size changes, keeping the effect responsive.

---

## 5. Pointer Tracking State

```jsx
let prev = null;

```

- `prev` stores the previous mouse position inside the hero section.
- It is used to draw continuous strokes instead of disconnected dots.

---

## 6. Mousemove Handler – Erasing Brush

```jsx
hero.addEventListener("mousemove", (e) => {
  const r = hero.getBoundingClientRect();
  const x = e.clientX - r.left;
  const y = e.clientY - r.top;

  if (!prev) prev = { x, y };

  ctx.lineCap = "round";
  ctx.lineJoin = "round";
  ctx.lineWidth = 90;
  ctx.beginPath();
  ctx.moveTo(prev.x, prev.y);
  ctx.lineTo(x, y);
  ctx.stroke();

  prev = { x, y };
});

```

### Detailed behavior:

1. **Coordinate transformation**
    - `e.clientX` / `e.clientY` give the mouse position relative to the viewport.
    - Subtracting `r.left` and `r.top` converts this to coordinates relative to the hero element.
    - These `(x, y)` coordinates correspond to the same coordinate system used with `ctx` (because of the earlier `setTransform`).
2. **Stroke initialization**
    - If `prev` is `null`, this is the first movement after entering the hero; we initialize `prev` to the current position to avoid a line from `(0,0)`.
3. **Brush styling**
    - `lineCap = "round"` and `lineJoin = "round"` create smooth, circular-ended strokes.
    - `lineWidth = 90` controls the effective brush radius (eraser thickness).
4. **Stroke drawing**
    - `beginPath()` starts a new path for the stroke.
    - `moveTo(prev.x, prev.y)` sets the starting point of the stroke.
    - `lineTo(x, y)` draws a straight segment from the previous point to the current point.
    - `stroke()` renders the path.
5. **Erasing effect**
    - Because `globalCompositeOperation` is set to `"destination-out"`, this stroke **removes** pixels from the grayscale image instead of drawing visible color.
    - The removed pixels become transparent, revealing the full-color background image rendered behind the canvas.
6. **State update**
    - `prev` is updated to the current `(x, y)` so that the next mousemove event draws a continuous stroke.

---

## 7. Mouseleave Handler – Resetting the Stroke

```jsx
hero.addEventListener("mouseleave", () => prev = null);

```

- When the cursor leaves the hero area, `prev` is reset.
- This prevents the next mouse movement (when re-entering) from drawing an unintended long line from the last point before exit.

---

## Overall Flow

1. The hero section has a **full-color background image** via CSS (`::before`).
2. A `<canvas>` on top draws a **full grayscale version** of a similar image.
3. The canvas uses `destination-out` compositing, so drawing with strokes acts like an eraser.
4. Mouse movements over the hero trigger strokes on the canvas, erasing grayscale pixels and revealing the color background beneath.
5. Resize logic keeps the effect crisp and aligned on different screen sizes.