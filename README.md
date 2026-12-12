# Aster VRM Blendshape Editor

A browser-based VRM blendshape editor prototype with a three-panel desktop-style layout inspired by the supplied reference image.

## Current prototype

- Import VRM 0.x / VRM 1.0 and GLB files for preview.
- Three-panel Asset Browser, Asset Preview, and Property Editor layout.
- Inspect and edit mesh morph-target weights.
- Inspect and edit VRM expressions when present.
- Face-view and full-model camera framing.
- Reset all blendshape values.
- Export a JSON blendshape inventory preset.
- Compact mobile panel navigation; landscape keeps the three-panel layout.

## Run

Open `index.html` through GitHub Pages or a static web server. The editor loads Three.js and `@pixiv/three-vrm` from jsDelivr, so an internet connection is required.

## Current limitations

This is an initial working editor prototype. JSON preset export is not VRM export. Saving edited morph values back into a VRM file, editing individual expression-to-morph bindings, and full asset-browser operations are not implemented yet.
