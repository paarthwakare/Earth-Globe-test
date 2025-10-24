# Overview
This is a single-file web app that renders a realistic, interactive, rotating Earth globe using HTML, CSS, and JavaScript. It uses Three.js for 3D rendering, includes separate cloud layers, soft atmospheric glow, and a star field backdrop. You can orbit, zoom, pause/resume rotation, and adjust the rotation speed.

Key features:
- 3D Earth with day texture, bump, and specular maps for terrain and water highlights
- Semi-transparent cloud layer rotating at a slightly different speed
- Procedural star field background
- Smooth camera orbit controls (drag to rotate, scroll to zoom)
- UI controls: pause/resume, speed slider, toggle clouds, toggle stars
- Lightweight loader with progress

# Setup
No build steps are required.

1. Save the provided HTML as index.html.
2. Open index.html in a modern browser (Chrome, Edge, Firefox, or Safari).

The app loads:
- Three.js and OrbitControls from the unpkg CDN
- Public Earth textures from GitHub (NASA Blue Marble derived)

Internet access is required for the first load of libraries and textures.

# Usage
- Drag to orbit the camera around the globe.
- Scroll to zoom in/out.
- Press Space or click the Pause button to pause/resume rotation.
- Use the Speed slider to adjust rotation speed (0x to 3x).
- Toggle the Clouds and Stars checkboxes to show/hide those layers.

Controls are available in the floating panel at the top-left corner.

If you need to embed this in another page, copy the entire file content of index.html or move the script into your project and keep the Three.js and texture URLs accessible.