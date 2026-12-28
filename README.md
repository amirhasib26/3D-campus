# BUTEX Campus Atlas — 3D Explorer

A responsive, browser-based 3D map prototype for Bangladesh University of Textiles (BUTEX).

## Features
- Satellite imagery (Esri World Imagery) with OpenStreetMap raster fallback.
- Reference-based approximate campus boundary and separately extruded building footprints.
- 3D / top-down view controls, building selection, search, categories and an indicative walking line.
- DCE laboratory directory: Synthesis, Analytical, Testing and Application.
- Accuracy notices: room locations, floor plans, heights, boundary and route are not presented as survey-verified.

## GitHub Pages
Enable **Settings → Pages → Deploy from a branch → main → /(root)** if the workflow-based deployment is not enabled. The included workflow also deploys the root directory on pushes to main.

Expected URL: https://amirhasib26.github.io/3D-campus/

## Important accuracy notes
This is a first-pass model aligned approximately to the supplied satellite screenshot, using an approximate anchor at 23.76031° N, 90.40067° E. The polygon outlines are manually traced from visible roof forms; heights and building labels are provisional. DCE laboratory categories are listed, but their precise room/building positions are not claimed. No floor plan was supplied, so interior floor exploration is not fabricated. The drawn walk line is indicative and needs on-site validation.

For a survey-grade digital twin, add the official cadastral boundary, building footprint coordinates, verified pedestrian paths, approved floor plans and room schedules.

## Credits
Satellite basemap © Esri and imagery contributors. Street-map fallback © OpenStreetMap contributors. Campus reference photographs and screenshot supplied by the project owner. 3D geometry is an original approximation.
