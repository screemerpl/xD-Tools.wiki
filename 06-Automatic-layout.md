# Automatic layout

The **magic wand** in the Tools panel fills in every page of the project from the album's own artwork and track list. It is the fastest route from "I have a disc" to "I have something to print".

It builds each page **onto the template that page already has** -- it does not change your choice of shape. A page using one of your own templates is left alone entirely: the automatic layout only knows the built-in shapes, and a template you saved yourself may already have exactly what you wanted on it.

Fill in album and artist in **Metadata...** first - that is what it searches by. If there is no cover art yet it looks one up before starting.

> [!WARNING]
> It **replaces the contents of every page it builds** and resets the undo history, so it asks for confirmation first. The metadata itself is left alone.

## What it builds

**The disc label**: the full-face template, the cover art stretched across it and then cropped to the cut outline, and the MiniDisc logo on the shutter sticker. The insertion-orientation triangle and its label stay on top of the artwork rather than being buried under it.

That mark also **changes colour to suit the cover**: black or white, whichever stays readable against the top of that particular sleeve. Left at its default black it was still there over a dark full-bleed cover, just invisible, which looks exactly like having lost it.

![The J-card, with every colour taken from the cover itself.](img/main-jcard.png)

*The J-card, with every colour taken from the cover itself.*

**The J-card**, in three panels:

- **Front** - the cover art, turned a quarter turn so its top edge runs down the left side of the card, filling the panel, with a small MiniDisc logo in the corner.
- **Spine** - a band in an accent colour picked out of the cover, carrying the year, album and artist turned to read down it.
- **Back** - the cover's most common colour, with the numbered track list, split into two columns once the list gets long, and the running time at the foot.

The front and back are turned in *opposite* directions on purpose: the card wraps around the case, so the back ends up the other way up.

> [!NOTE]
> Everything it produces is ordinary layers. Move them, restyle them, delete them - it is a first draft, not a finished design.

## The case back, if there is one

A CD project with a case back gets that laid out too: the album and artist run down **both** side strips -- which side of a case is visible depends on how it was shelved -- with the track list on the panel between them, in the cover's own colours.

![The tray card: a printed strip down each side of the case, the track list on the panel that sits behind the disc.](img/cd-back.png)

*The tray card: a printed strip down each side of the case, the track list on the panel that sits behind the disc.*

> [!NOTE]
> This page keeps whatever template you gave it -- as every page now does. It was the first one to work that way, because it only exists at all because you added it and chose its shape, and the layout has no business undoing that.

## Clip Layers and Bake Layers

**Clip Layers** trims everything to the printable area: layers entirely outside it are removed, images that hang over the edge are cut back to it. The automatic disc layout uses this to trim the deliberately oversized cover down to the cut outline.

**Bake Layers** flattens the whole page into a single image, exactly as the PNG export would render it. Useful for locking a finished design; note that a baked layer's resolution is fixed for good, which is why it renders at a higher DPI than a normal export.
