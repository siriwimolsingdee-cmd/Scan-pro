# ScanPro Studio v2 — Layer Editor Prototype

A free, mobile-friendly, single-page design editor prototype for GitHub Pages.

## Included in this first version
- Import an image as a separate layer (original file data is retained in the project)
- Add editable text and basic shapes
- Select and drag layers on the canvas
- Rename, recolor, resize text, change opacity, show/hide layers
- Reorder, duplicate, and delete layers
- Undo/redo, export PNG, save/open project JSON
- Responsive layout for Android browsers

## Important limitation
This is the first layer-editor foundation. It does **not yet automatically decompose a flattened JPG/PNG into the original text, objects, and background**. That requires OCR, object segmentation, and often background reconstruction. The app keeps the original image intact and lets users add/edit separate layers without destructively altering it.

## Publish on GitHub Pages
Upload/replace `index.html` in the root of the existing public repository. Keep `manifest.json`, `sw.js`, and `icon.svg` if already present. Then open the existing GitHub Pages URL.
