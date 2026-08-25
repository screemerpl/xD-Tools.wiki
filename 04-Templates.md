# Templates

A template is the physical shape of the thing you are printing: its size, its corners, and where it folds. xD-Tools ships with twelve, across the three media.

| Template | What it is |
| --- | --- |
| MiniDisc Disc Label | The classic 37 x 52 mm sticker for the front of the disc, with a 3 mm chamfer on the top-left corner and rounded corners elsewhere. |
| MiniDisc Disc Label (with Slider) | The same, plus a separate small sticker for the cartridge's sliding shutter. |
| Full disc label | A label covering the whole 71 x 68 mm face of the cartridge, inset by a 0.8 mm margin, with the shutter cut out of it. |
| Full disc label (with Slider) | The full face plus the shutter sticker, nested into the cutout it sits in. What File > New offers a new MiniDisc project by default. |
| MiniDisc Cover (J-Card) | The three-panel insert for the case: front, spine, back. |
| MiniDisc Cover (J-Card + Window) | The same with a 40 x 40 mm window die-cut through the front, so the disc shows through it. |
| CD Disc Label (Standard Hub) | A ring for the face of a CD-R: 117 mm across with a 35 mm hole for the hub. |
| CD Slim Case Insert (Front) | A single 120 x 120 mm card -- the front of a slim case, with no fold and no track list. |
| CD Slim Case Insert (Folded, 2 Panels) | 240 x 120 mm creased down the middle: the cover on the right panel, the track list on the left, read through the clear back of the case. |
| CD Jewel Case Back (Tray Card) | 151 x 117.5 mm: a 138 mm panel with a 6.5 mm printed spine either side, for the tray behind the disc. |
| Cassette J-Card | The 4 x 4 inch inlay card: front, spine and a tuck-in flap. |
| Cassette Shell Label | 90 x 40.8 mm, cut around the reel opening, with the top corners taken off at 45 degrees. One per side. |

> [!NOTE]
> The **shutter** is the sliding panel on the cartridge that keeps dust off the disc - the deck pushes it aside to reach the surface. It is not the write-protect tab, which is a separate small catch on the cartridge's edge and never gets a label. Because the shutter has to keep sliding, the full-face templates cut a channel for its whole travel rather than just its resting position: a label over that channel would jam it shut.

![Templates > Manage Templates.](img/templates.png)

*Templates > Manage Templates.*

## Verified and unverified

A template is marked **Verified** once its dimensions have been checked against a real part. When you are looking at a page whose template is not verified, the status bar says so - measure your own case, correct the numbers here, and tick the box before cutting anything for real.

## Making your own

Built-in templates can be edited but not deleted, so File > New always has something to offer. Ones you add yourself can be deleted freely.

**Tools > Save as Template...** captures the current page's shape *and everything on it* as a new template, so a layout you like can be the starting point for the next disc.

## Adding and removing pages

A project starts with two pages -- the disc label and the cover -- and a CD project can have a third: the **case back**, the tray card that sits behind the disc, with a printed strip down each side of the case. It is offered when the project is created (the **Case back** row, which starts at *(none)*), and can be added or dropped later with the **+**/**-** buttons on the toolbar, next to the page selector.

**+** asks everything about the new page in one window: which page, which template, and whether to start it empty or fill it in from the album straight away. The list of templates follows the page you choose, and the fill-it-in option is greyed out for a template the automatic layout has no recipe for.

> [!NOTE]
> The disc label and the cover are part of every project and cannot be removed. Only the optional pages can, and removing one deletes everything on it -- so it asks first, and resets the undo history afterwards.

## Changing a template later

The **Template** dropdown on the toolbar, next to the page selector, lists every template available for the page you are on. Picking one of your own -- built with **Save as Template...** or added in the Template Manager -- switches the page onto it right away. Picking a built-in one asks first, and offers a choice: start the page **empty**, or build it fresh from the project's metadata with **Generated from Metadata**, which works for every template that ships with the program. It is greyed out in one case only: a built-in template you have renamed, which no longer matches any layout by name.

> [!WARNING]
> Either way, this **clears the page**: every layer on it is removed and the undo history is reset. The other page and the metadata are untouched.

## Rebuilding a page

Two buttons on the toolbar rebuild the page you are looking at from the project's metadata without touching its template. **Regenerate** uses the page's own default fonts and styling, which also makes it the way back after you have tried a different face on it. **Regenerate with Font...** opens the font picker instead: choose a face and the page is redrawn with it there and then, so you see the result before you keep it. Only the family is taken from your choice -- sizes and weights still come from the layout, which fits them to each panel.

> [!WARNING]
> Both clear the page and reset the undo history, and both ask before they do. On a page using one of your own templates there is nothing to rebuild -- the automatic layout only knows the built-in shapes -- and you are told so rather than left wondering why nothing happened.
