# Getting started

## Installing

If you have the packaged build, run `xD-Tools.exe`. From source:

- `python -m venv .venv`
- `.venv\Scripts\pip install -e ".[dev]"`
- `.venv\Scripts\python -m mdtools.main`

## Choosing a language

**Help > Language** offers English, Polski and Japanese. The change needs a restart, and the dialog offers to do it for you.

## The startup screen

xD-Tools opens on a short list of what you might want to do: reopen one of the last few projects, browse for another one, or start a new one.

![The startup screen. Remote... only appears once the adapter is enabled.](img/startup.png)

*The startup screen. Remote... only appears once the adapter is enabled.*

- **Open Selected** / double-click - reopen a recent project.
- **Open Other Project...** - browse for a `.mdproj` file anywhere.
- **New Project...** - choose the medium, then a template for each page it has.
- **Multiprint...** - put artwork from several different projects on one sheet of paper. This one does not open a project at all; it is a standalone job.
- **Remote...** - the software remote. Also standalone, and only shown when MDRem is enabled.

## A project is its pages plus metadata

How many pages, and which, comes from the medium. A MiniDisc project holds a **Disc Label** and a **Cover / J-Card**. A CD project holds a disc label and a **Case Insert**, and can take a **Case Back** as a third. A cassette project has no disc label at all: it holds the inlay **J-Card** and one **shell label per side**. You switch between them with the dropdown at the top left of the main window.

Alongside the pages, every project holds the album title, artist, year and track list - which the designs, the titling and the automatic layout all draw on.

![File > New asks for one template per page.](img/new-project.png)

*File > New asks for one template per page.*

**File > Save** (Ctrl+S) writes all of that - both designs, the metadata, and any images you placed - into a single `.mdproj` file. Images are embedded, not linked, so moving the project or deleting the original picture cannot break it.

## Closing a project

**File > Close Project** (Ctrl+W) brings the startup screen back rather than quitting, so moving on to another disc is not a trip through relaunching the program. The window's own close button does the same thing. If there are unsaved changes you are asked about them first.

To leave xD-Tools altogether, use **File > Exit**, or cancel the startup screen when it reappears.

## Where your projects are saved

The first time you save, xD-Tools proposes **Documents\MiniDiscProjects** and a file name built from the album itself - `Skillet - Unleashed (2016).mdproj`. That is the same line the deck is told to display, so the file on your computer and the title on the disc agree with each other.

Other file dialogs start somewhere sensible too: **Add Image...** and cover art open in your Pictures folder, and the SVG, PNG and PDF exports open **next to the project they came from**, so the design and the files that cut and print it stay together.
