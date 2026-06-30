# Photo → 3D

Turn **any image** into an interactive 3D scene, right in the browser.

Paste an image URL (or pick a preset) and it becomes a depth-displaced 3D mesh you can
look around with your mouse (or by tilting on mobile). No upload, no server — the depth
is estimated client-side from the image and rendered with WebGL.

**Live:** https://garettwong.github.io/photo-3d/

## How it works
- The image is routed through a CORS image proxy so its pixels are readable from any host.
- A depth map is built in-browser (blurred luminance + a radial center bias).
- A subdivided plane is displaced along Z by that depth in a Three.js vertex shader.
- The camera parallaxes to your pointer / device orientation, with a gentle idle sway,
  plus a cinematic vignette and film grain.

Single self-contained `index.html` (Three.js r128 from CDN). Built as a clean, safe
equivalent of the "build-site" image→3D idea.
