# Potatoid generator

A single static page (`index.html`), no build step. three.js r170 is loaded from cdn.jsdelivr.net, so an internet connection is needed.

## Run

```
cd potatoid
python3 -m http.server 8000   # then open http://localhost:8000
```

Double-clicking `index.html` (file://) also works in Chrome, Firefox and Safari. Any static host works for publishing; the public site is served by GitHub Pages at https://alegouhy.github.io/potatoid/ (`.nojekyll` keeps the files as they are).

## Use

- Left side, the main shape: icosphere level (0–7), mesh edges, reset, undo / redo, background weight w0, σ for new points, shadow shapes, one Export mesh button with a format menu (OBJ / STL / PLY binary / VTK legacy POLYDATA / VTP XML PolyData, with normals), save / open points (JSON); mesh edges are shown by default.
- Retriangulate (left side) evens out triangles stretched by the deformation with about the same vertex count: it samples the sphere with a density proportional to the deformed area, then runs Lloyd-like steps (convex hull of the points on the sphere = spherical Delaunay triangulation, edge flips to be Delaunay on the deformed surface, move each vertex to the area-weighted centroid of its triangles, pull back to the sphere with the backward flow φ⁻¹). Control points keep their rest positions, so the shape is unchanged; moving the level slider returns to a plain icosphere.
- Shadow shapes (left side, under Main shape): add shadow shapes (up to 8), each at its own signed distance d from the main shape (+ grows, − shrinks), with a distance slider plus a field to type it, an eye button to show / hide, and remove. They are not editable; they are recomputed whenever the main shape changes. Each is the level set {sdf = d} of the signed distance to the main shape, not a scaling: growing fills pockets, shrinking makes parts thinner than 2|d| vanish and can split the shape, with no folds. The distance is sampled on a grid (exact near the surface, carried outward by 8 closest-point sweeps, signed with angle-weighted pseudo-normals), a surface net extracts the level set, and each vertex is then projected onto it exactly (closest point through a bounding volume tree). A coarser grid is used while dragging. The export menu picks which shape to export (main or a shadow); save / open points and undo include the shapes.
- Right side, the selected control point: point list, Move / Rotate / Scale gizmo, its σ, and its local affine as an editable 4×4 homogeneous matrix [A | t; 0 0 0 1] (A any 3×3 with positive determinant, t the handle relative to the rest position). Copy / Paste moves a matrix from one point to another (it is also copied to the clipboard as tab-separated text). Reset to identity, Delete.
- Click the surface to place a control point and drag its gizmo to deform. W / E / R switch the gizmo, Del deletes, Esc deselects, Ctrl+Z / Ctrl+Shift+Z undo / redo. Drag elsewhere to turn the view (a trackball: it turns freely in every direction, no lock at the poles), right-drag to pan, scroll to zoom.

## Model

Point i: rest centre c_i on the sphere, Gaussian weight w_i(x) = exp(-|x - c_i|² / 2σ_i²), affine transform T_i(x) = c_i + A_i (x - c_i) + t_i, with A_i an arbitrary 3×3 matrix with positive determinant (edited directly, or by the gizmo: rotations and scales compose on the left) and c_i + t_i the handle position. The identity has the constant weight w0.

Log-Euclidean polyaffine fusion: v(x) = Σ w_i(x) log(T_i) x̃ / (w0 + Σ w_j(x)), with log(T_i) the principal log of the 4×4 homogeneous matrix (inverse scaling and squaring). The deformation is the flow of v over unit time, integrated with RK4 (8 steps, 3 while dragging), so it is smooth and invertible. Because the weights are normalized with w0, the surface under a point travels part of the way to its handle; a small dot and line show where it lands.

A new point starts as a pure translation from its rest position to the clicked spot, so placing it barely changes the shape.

Each section title has a ? button that shows its help.

## Privacy

On the public site only (alegouhy.github.io), visits (referring site, location, browser, screen size) and the use of the main features (fixed event names: add-point, add-shadow, retriangulate, export-<format>, save-points, open-points) are counted with GoatCounter, without cookies. Shapes, points and file names are never sent.
