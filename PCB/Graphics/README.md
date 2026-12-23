# Import Geometry into KiCAD
Getting exact shapes into KiCAD is slightly annoying. 
This file explains the workflow used here.

## Function graphs (parabola, hyperbola)
1. Create .svg files with gnuplot: ```gnuplot <file>.plt```
2. Use Inkscape to make the stroke width 1.5mm (It should be possible to do this with gnuplot but no idea how.)
3. Import graphics into KiCAD, ungroup, move to correct position
4. Create Polygon from Selection, Create Bounding Hull
5. Create Lines from Selection, then manually remove unwanted segments

## Geometry created inside KiCAD (Penrose tiles)
1. Create a line (using Start/Angle/Length)
2. Create outsets from Selection: 0.75mm
3. Create Polygon from Selection: Use centerlines
4. Unfill polygon, move to Edge.Cuts layer.

## QR Code
1. Generate SVG e.g. on https://goqr.me/
2. Import into KiCAD, scale 0.3
3. Ungroup, remove background square, group
