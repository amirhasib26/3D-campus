# BUTEX Campus Atlas — 3D Explorer

A responsive, browser-based 3D campus prototype for Bangladesh University of Textiles (BUTEX).

## Current model
- Separate rectangular building blocks instead of irregular roof-polygon extrusions.
- Each building is assembled from stacked floor-height block elements, with visible floor divisions.
- Building blocks remain individually selectable and searchable.
- Satellite imagery (Esri World Imagery) with OpenStreetMap raster fallback.
- Approximate campus boundary, central open space, entrance marker and indicative walking line.
- 3D and top-down view controls.

## GitHub Pages
The included workflow deploys the root directory on pushes to the main branch.

Expected URL: https://amirhasib26.github.io/3D-campus/

## Accuracy notes
The model is aligned approximately to the supplied satellite screenshot, using an approximate anchor at 23.76031° N, 90.40067° E. Rectangular building footprints are a simplified block-model interpretation of the supplied imagery rather than surveyed outlines. Building heights and visible floor divisions are illustrative estimates. Names and functions remain provisional. The route is indicative and needs on-site validation. No interior layout is fabricated because approved floor plans were not supplied.

A survey-grade digital twin would require the official cadastral boundary, measured building footprints and heights, verified pedestrian paths and approved architectural floor plans.

## Credits
Satellite basemap © Esri and imagery contributors. Street-map fallback © OpenStreetMap contributors. Campus reference photographs and screenshot supplied by the project owner. 3D geometry is an original approximation.
