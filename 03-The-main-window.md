# The main window

![The disc label page, laid out automatically from an album.](img/main-disc.png)

*The disc label page, laid out automatically from an album.*

## The canvas

The middle of the window is the page you are editing, drawn at its real physical size. The red and blue lines are the template's cut and fold lines - they are always drawn on top of your artwork so you can see where the edges are, and they never appear in an exported PNG. The hatched area outside them is the part that gets cut away.

- **Zoom In / Zoom Out / 100% / Fit** on the toolbar, or Ctrl with the mouse wheel, or Ctrl+= and Ctrl+-.
- **Grayscale** previews the page the way a black-and-white print will look, with brightness and contrast sliders that appear next to it. It is view-only - the canvas goes read-only while it is on - and what you dial in here is what Export Print PNG (Grayscale) will use.

Above the canvas are two toolbars. The upper one is the ordinary file and edit row every program has - New, Open, Save, Print, Undo, Redo, Cut, Copy, Paste and Delete - and every button on it is the same command as the menu entry of the same name, with the same keyboard shortcut. The lower one belongs to the page in front of you: which page, which template, the zoom controls and the grayscale preview.

## The three panels

**Tools** (left) adds things to the page: text, a filled rectangle, an image from a file, an image from the built-in gallery, or text taken straight from the project's metadata. **Metadata...** - the album's own details - lives here too, beside the layers it feeds. Below the separator are the four page-wide operations - Clip Layers, Bake Layers, Save as Template and Auto-Layout. Every button is icon-only; hover for its name.

**Properties** (top right) edits whatever is selected, and shows only the fields that apply to it: text gets its content, size, font and colour; a rectangle gets a colour; an image gets neither. **Probe...** picks a colour off the canvas itself, which is how you match text to a colour in the cover art.

**Layers** (bottom right) lists everything on the page, front to back. Select, rename, reorder with Move Up / Move Down, or delete. The template outline is not a layer and cannot be touched here.

> [!NOTE]
> All three panels can be closed and reopened from the **View** menu, and dragged out into floating windows.

## While something is recording

Recording, ripping, burning and title-writing each happen in a window of their own - and while one of them is working, its **close button (X)** puts the window away instead of stopping it. The work carries on: the main window becomes usable again, and a progress bar appears along the bottom, above the status bar. It shows overall progress, the current track where there is one, a **Stop** button, and **Show recording window** to bring the window back.

> [!NOTE]
> With nothing running, X closes the window as it does anywhere else. Stopping the work is what **Stop** is for - and the button beside it says **Cancel** while something is running and **Close** when it is not, so the one that throws the work away and the one that merely shuts a finished window never look alike.

The bar stays for as long as that window is open, even once the work itself has finished - it is the only way back to a window you have hidden, so it does not go away until the window does.

> [!NOTE]
> Only one of these can run at a time. While one is going, starting another - or closing xD-Tools - is refused: they would be fighting over the same adapter, drive or sound device.

## Which project is open

Once a project has been saved, the title bar shows its file name - *Kind of Blue - xD-Tools*. That name is in the taskbar and Alt+Tab too, which is what tells two xD-Tools windows apart. A project you have not saved yet has no file name to show, so it stays *xD-Tools - Retro Media Studio*.

## Moving, scaling and rotating

- Drag an item's **body** to move it.
- Drag a **corner handle** (blue square) to resize. By default width and height change independently; hold **Ctrl** to keep the proportions.
- Drag the **circle above it** to rotate. Hold **Ctrl** to snap to 10-degree steps, which is how you get an exact quarter turn.
- Delete or Backspace removes the selection.

Everything goes through undo (Ctrl+Z), including the automatic layouts.
