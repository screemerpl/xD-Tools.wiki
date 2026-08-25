# The main window

![The disc label page, laid out automatically from an album.](img/main-disc.png)

*The disc label page, laid out automatically from an album.*

## The canvas

The middle of the window is the page you are editing, drawn at its real physical size. The red and blue lines are the template's cut and fold lines - they are always drawn on top of your artwork so you can see where the edges are, and they never appear in an exported PNG. The hatched area outside them is the part that gets cut away.

- **Zoom In / Zoom Out / 100% / Fit** on the toolbar, or Ctrl with the mouse wheel, or Ctrl+= and Ctrl+-.
- **Grayscale** previews the page the way a black-and-white print will look, with brightness and contrast sliders that appear next to it. It is view-only - the canvas goes read-only while it is on - and what you dial in here is what Export Print PNG (Grayscale) will use.

## The three panels

**Tools** (left) adds things to the page: text, a filled rectangle, an image from a file, an image from the built-in gallery, or text taken straight from the project's metadata. **Metadata...** - the album's own details - lives here too, beside the layers it feeds. Below the separator are the four page-wide operations - Clip Layers, Bake Layers, Save as Template and Auto-Layout. Every button is icon-only; hover for its name.

**Properties** (top right) edits whatever is selected, and shows only the fields that apply to it: text gets its content, size, font and colour; a rectangle gets a colour; an image gets neither. **Probe...** picks a colour off the canvas itself, which is how you match text to a colour in the cover art.

**Layers** (bottom right) lists everything on the page, front to back. Select, rename, reorder with Move Up / Move Down, or delete. The template outline is not a layer and cannot be touched here.

> [!NOTE]
> All three panels can be closed and reopened from the **View** menu, and dragged out into floating windows.

## Moving, scaling and rotating

- Drag an item's **body** to move it.
- Drag a **corner handle** (blue square) to resize. By default width and height change independently; hold **Ctrl** to keep the proportions.
- Drag the **circle above it** to rotate. Hold **Ctrl** to snap to 10-degree steps, which is how you get an exact quarter turn.
- Delete or Backspace removes the selection.

Everything goes through undo (Ctrl+Z), including the automatic layouts.
