Looking at the (structure) of the level files, a lot seems possible. However, the actual renderer disregards lots of properties and has some quirks. In our effort of documenting the entire game, we did some practical research into the render engine. These are our findings.

# Quirks
## 1-wide fluids
A single-tile fluid is possible and fully functional, but is rendered weird. The engine tries to render both sloped edges at the same time. The render order renders the tile background first, and after both the edges. This causes the slopes to overlap

**NOTE:** Due to a different renderprocess in our editor, it does work as expected.
