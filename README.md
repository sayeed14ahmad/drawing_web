# Drawing App

A lightweight browser-based drawing app built with HTML, CSS, and JavaScript. Draw freehand or create basic shapes on a canvas, then download the result as an image.

## Key Features

- Draw freehand with a brush or erase with the eraser.
- Create rectangles, circles, and triangles, with an option to fill shapes.
- Choose a drawing color and adjust the brush or eraser size.
- Clear the canvas or download the drawing as a JPEG image.
- Use mouse or touch input; the layout adapts to narrow screens.

## Tech Stack

- HTML
- CSS
- JavaScript
- Canvas 2D API
- Google Fonts (Poppins) and Iconify are referenced from external CDNs.

## Project Structure

```text
.
├── draw1.html         # App page and drawing controls
├── JS/
│   └── draw.js        # Canvas drawing behavior and input handlers
├── css/
│   └── draw1.css      # Layout and responsive styling
└── images/
    ├── icon-brush.png # Brush cursor
    └── square1.png    # Eraser cursor
```

## Run Locally

No build step or package installation is required. From the repository root, start a local web server:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000/draw1.html> in a browser. The app loads its CSS, JavaScript, and cursor images using relative paths.
