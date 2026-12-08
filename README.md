# Chitrakar

An original, lightweight YouTube thumbnail editor. Open the Pages site or download index.html and open it locally. Project → Save offline editor also saves a standalone copy. No libraries, analytics, accounts, or uploads.

## Structure

- index.html: interface, styles, Canvas renderer, object layers, history and project persistence.
- README.md: usage and release convention.

Pick a canvas preset, add a background, then add text, shapes or photos. The banner safe area is a guide only; it is not exported. Eraser strokes erase the composite below them. Some old browsers lack Canvas filters. Script rendering uses fonts installed on the device. For large projects, use Save JSON if browser storage fills.

## Release snapshots

The root always contains the latest version. Future version2/ and version3/ folders each keep a standalone snapshot with its own index.html.
