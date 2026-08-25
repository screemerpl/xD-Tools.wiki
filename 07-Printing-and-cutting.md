# Printing and cutting

## The two exports

The design leaves xD-Tools as two files that describe the same object in two ways.

| Export | Contains | For |
| --- | --- | --- |
| **Export Print PNG...** | Your artwork, at 300 DPI by default, clipped to the template outline - transparent outside it, including the chamfered and rounded-away corners. | Printing. |
| **Export Cut SVG...** | Only the cut and fold lines of the current page, in real physical units. No artwork. | The cutting machine. |
| **Export Print PNG (Grayscale)...** | The same artwork converted to grey, with a brightness/contrast dialog and a live preview first. | Mono printers. |

## The Cricut route

1. Export the PNG and print it on your sticker or card stock.
2. Import the SVG into Cricut Design Space.
3. Use **Print Then Cut**: the machine finds the printed sheet's registration and cuts the SVG's outline exactly onto it.

The SVG carries real millimetres, so nothing needs scaling by hand at the other end.

## Orientation, and one label per sheet

The Print window has a **Page Size** and an **Orientation**. Landscape is not decoration: a CD's folded slim-case insert is 242mm wide, and no portrait sheet takes it upright - on a portrait A4 it can only be printed turned a quarter turn.

**Each label on its own sheet** does what it says, and for a CD project it is switched on for you. The reason is arithmetic rather than taste: a CD label (118mm) beside that insert (242mm) needs 363mm of a sheet that offers 287mm, so the two cannot share one however they are turned. With the option on, the preview shows one sheet at a time - the **Showing** box picks which - and printing, Export PDF and Export PNG all walk both. A PNG holds one page, so exporting two sheets writes two files, numbered.

![A CD project's print layout: the disc label on its own sheet, the folded insert on another.](img/cd-print.png)

*A CD project's print layout: the disc label on its own sheet, the folded insert on another.*

## Printing directly

**File > Print...** skips the export step: it lays several copies of both pages onto one sheet of A4 or Letter, auto-arranged into a grid you can then drag around by hand. Right-clicking a copy turns it 90 degrees, which is often what makes one more fit.

![File > Print. The preview is the physical sheet.](img/print.png)

*File > Print. The preview is the physical sheet.*

From here you can send it to a real printer, or save exactly what is shown as a PDF or a PNG.

**Multiprint...**, on the startup screen, does the same thing across *different* projects - add artwork from several saved `.mdproj` files onto one sheet, so a stack of discs is one print run instead of six.
