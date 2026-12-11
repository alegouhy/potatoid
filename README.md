# Potatoid generator

A single static page (`index.html`), no build step. three.js r170 is loaded from cdn.jsdelivr.net, so an internet connection is needed.

## Run

```
cd potatoid
python3 -m http.server 8000   # then open http://localhost:8000
```

Double-clicking `index.html` (file://) also works in Chrome, Firefox and Safari. Any static host works for publishing; the public site is served by GitHub Pages at https://alegouhy.github.io/potatoid/ (`.nojekyll` keeps the files as they are).

## Use

- Left side, the main shape: initial shape (sphere, ellipsoid with axes 1.4 × 1 × 0.75, or bean: an ellipsoid bent around the z axis; changing it keeps the control points), icosphere level (0–7), alpha of the main shape on one line with its field, slider and an eye button to show / hide it (1 solid, 0 invisible; by default it turns see-through while a sister inside it is shown), mesh edges, reset, undo / redo, background weight w0, σ for new points, sister shapes, one Export mesh button with a format menu (OBJ / STL / PLY binary / VTK legacy POLYDATA / VTP XML PolyData, with normals), save / open points (JSON); mesh edges are shown by default. Every slider has a number field next to it (type a value, Enter applies). The two side panels have different colours.
- Retriangulate (left side) evens out triangles stretched by the deformation with about the same vertex count: it samples the sphere with a density proportional to the deformed area, then runs Lloyd-like steps (convex hull of the points on the sphere = spherical Delaunay triangulation, edge flips to be Delaunay on the deformed surface, move each vertex to the area-weighted centroid of its triangles, carry it back to the sphere through the mesh: closest point on one of its triangles, same barycentric coordinates on the sphere). Carrying points back through the mesh rather than the backward flow φ⁻¹ keeps strongly stretched parts, such as a protuberance pulled out by one point, as evenly meshed as the rest. Control points keep their rest positions, so the shape is unchanged; moving the level slider returns to a plain icosphere.
- Sister shapes (left side, under Main shape): add sister shapes (up to 8), each at its own signed distance d from the main shape (+ grows, − shrinks), on two lines: the distance (field and slider), then alpha (field and slider; 1 solid, 0 invisible), an eye button to show / hide, and remove. Their mesh edges are shown when the main shape's are. They are not editable; they are recomputed whenever the main shape changes. Each is the level set {sdf = d} of the signed distance to the main shape, not a scaling: growing fills pockets, shrinking makes parts thinner than 2|d| vanish and can split the shape, with no folds. The distance is sampled on a grid (exact near the surface, carried outward by 8 closest-point sweeps, signed with angle-weighted pseudo-normals), a surface net extracts the level set, and each vertex is then projected onto it exactly (closest point through a bounding volume tree); a triangle that turns by more than about 45° in that step gets its corners back on the grid, and vertices on a sharp bend are relaxed. Shrinking is a morphological opening: shrink by |d| + r, then grow back by r, with r = min(|d|, 3 grid steps). The exact set at distance |d| has sharp ridges where opposite sides of a part thinner than 2|d| meet; the opening rounds them with radius r and leaves the rest at exactly |d| (vertices on a rounded ridge are slightly farther than |d|). Finally a few rounds of edge flips (Delaunay on the surface, never folding) and tangential smoothing, each vertex projected back onto the offset surface, turn the surface net's uneven triangles into even, well-shaped ones. See-through shapes draw a depth-only copy first, so only the side facing the camera (and its edges) shows. The sister shapes are computed in a Web Worker (a coarser grid while dragging, at most about 25k vertices each), so dragging stays smooth; the newest state is computed as soon as the previous request finishes. The export menu picks which shape to export (main or a sister); save / open points and undo include the shapes.
- Right side, the selected control point: point list, Move / Rotate / Scale gizmo, its σ, and its local affine as an editable 4×4 homogeneous matrix [A | t; 0 0 0 1] (A any 3×3 with positive determinant, t the handle relative to the rest position). Copy / Paste moves a matrix from one point to another (it is also copied to the clipboard as tab-separated text). Reset to identity, Delete.
- Click the surface to place a control point and drag its gizmo to deform. W / E / R switch the gizmo, Del deletes, Esc deselects, Ctrl+Z / Ctrl+Shift+Z undo / redo. Drag elsewhere to turn the view (a trackball: it turns freely in every direction, no lock at the poles), right-drag to pan, scroll to zoom.

## Model

Point i: rest centre c_i on the initial shape, Gaussian weight w_i(x) = exp(-|x - c_i|² / 2σ_i²), affine transform T_i(x) = c_i + A_i (x - c_i) + t_i, with A_i an arbitrary 3×3 matrix with positive determinant (edited directly, or by the gizmo: rotations and scales compose on the left) and c_i + t_i the handle position. The identity has the constant weight w0.

Log-Euclidean polyaffine fusion: v(x) = Σ w_i(x) log(T_i) x̃ / (w0 + Σ w_j(x)), with log(T_i) the principal log of the 4×4 homogeneous matrix (inverse scaling and squaring). The deformation is the flow of v over unit time, integrated with RK4 (4 steps, 2 while dragging; more steps change the result by less than 1e-5), so it is smooth and invertible. Because the weights are normalized with w0, the surface under a point travels part of the way to its handle; a small dot and line show where it lands.

A new point starts as a pure translation from its rest position to the clicked spot, so placing it barely changes the shape.

Each section title has a ? button that shows its help.

## Privacy

On the public site only (alegouhy.github.io), visits (referring site, location, browser, screen size) and the use of the main features (fixed event names: add-point, add-sister, retriangulate, export-<format>, save-points, open-points) are counted with GoatCounter, without cookies. Shapes, points and file names are never sent.
