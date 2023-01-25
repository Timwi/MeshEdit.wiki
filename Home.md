# Keyboard commands

## General

* **Ctrl+Z** or **Alt+Backspace** — Undo
* **Ctrl+Y** or **Alt+Shift+Backspace** — Redo
* **T** — Tools
* **Alt+F4** — Exit

## Selection

* **Ctrl+A** — Select all vertices
* **F** — Switch between having faces or vertices selected
* **Ctrl+0, Ctrl+1, ..., Ctrl+9** — Remember current selection
* **0, 1, ..., 9** — Restore remembered selection
* **Shift+0, Shift+1, ..., Shift+9** — Merge remembered selection with current
* **Tab** — Select next face
* **Shift+Tab** — Select previous face

## Display

* **Ctrl+Shift+N** — Toggle display of normal vectors
* **Ctrl+Shift+T** — Toggle display of texture coordinates (UV mapping)
* **[** — Zoom (drag a rectangle to zoom into an area)
* **]** — Reset zoom to include all vertices

## Faces

* **H** (while vertex/-ices selected) — Set associated faces as “locked” (won’t respond to selection)
* **Shift+H** (while vertex/-ices selected) — Set associated faces as “unlocked”
* **H** (while face(s) selected) — Toggle each selected face’s “locked/unlocked” state
* **Ctrl+C** — Copy to clipboard (note: can be text-edited)
* **Ctrl+V** — Paste from clipboard
* **R** — Reverse order of vertices in selected faces
* **Del** — Delete faces
* **+** — Merge two or more faces that share at least one edge
* **Shift+F** — With one or more vertices selected, selects all faces that include at least one of the selected vertices

## Vertices

* **Ctrl+C** — Copy to clipboard (note: can be text-edited)
* **Ctrl+V** — Paste from clipboard (number of selected vertices must match clipboard contents exactly)
* **Arrow keys** — Move by 1 unit
* **Ctrl+Arrow keys** — Move by 5 units
* **Shift+Arrow keys** — Enter an amount to move by
* **X, Y, Z** — Copy X-, Y- or Z-coordinate of first selected vertex into clipboard
* **Shift+X, Shift+Y, Shift+Z** — Paste X-, Y- or Z-coordinate to all selected vertices
* **Ctrl+Shift+X, Ctrl+Shift+Y, Ctrl+Shift+Z** — Enter X-, Y- or Z-coordinate directly
* **P** — Copy coordinates of selected vertices into clipboard (note: can be text-edited)
* **Shift+P** — Paste coordinates from clipboard. If number of vertices matches, they are pasted individually. If clipboard contains one coordinate triplet, all vertices are set to it.
* **N** — Copy normal vectors of selected vertices into clipboard (note: can be text-edited)
* **Shift+N** — Paste normal vectors from clipboard (works same as Shift+P).
* **R** — Reverse the order of the selection (does not modify the file in any way).
* **Alt+Arrow keys** — Spatially navigate from vertex to vertex. Keep Alt pressed and press an arrow multiple times to see how it works. You can also initially press two arrows (e.g. up and right) together to go diagonal.
* **+** — Create a new vertex in between two selected vertices.
* **Shift++** — Create a new face from selected vertices.
* **Del** — Delete selected vertices.
* **-** (minus) — Split a face in two along a new line connecting two selected vertices.

## Files

* **Ctrl+N** — New file (clear everything)
* **Ctrl+O** — Open
* **Ctrl+S** — Save (though note that once a filename is chosen, this happens at every edit automatically anyway)
