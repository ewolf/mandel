# mandel

"Almond bread fractals": a small browser demo that draws the Mandelbrot set on an HTML canvas, using plain
JavaScript with no build step.

## Running it

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000/
```

## Using it

- **Zoom in:** click and drag a rectangle on the image. The selected region is redrawn to fill the canvas.
- **Coordinates:** the FROM and TO boxes show the complex-plane coordinates under the mouse while you drag.
- **Back button:** each zoom is saved in the URL (`?start_x=…&end_x=…&start_y=…&end_y=…`), so you can go back
  to the previous view or bookmark a region.
- **Cycle colors:** the checkbox rotates the color palette to animate the bands around the set.

## How it works

For each pixel, the point `c` on the complex plane starts at `z = 0` and repeats `z = z² + c`:

- If `|z|` grows past 1000, the point escapes. It is colored by how many steps that took.
- If it hasn't escaped after 150 steps, the point is treated as part of the set and drawn black.

The view is 1000×500 pixels. The default region is real −3 to 3 and imaginary −1.5 to 1.5, and every view
keeps a 2:1 aspect ratio.

## Files

| File | What it is |
|---|---|
| `index.html` | The demo: canvas, escape-time loop, zoom, URL state and color cycling |
| `complex.js` | [Complex.js](https://raw.org/article/complex-numbers-in-javascript/) v2.4.2 by Robert Eisele (MIT license), for complex-number arithmetic |
| `brot.pl` | An early Perl sketch of the same algorithm, using `Math::Complex` |

## Not done yet

- Zooming out (for now, use the back button)
- Typing coordinates and jumping straight to them
- The selection rectangle leaves trails while you drag

## License

Artistic License 2.0. See [LICENSE](LICENSE). `complex.js` keeps its own MIT license.
