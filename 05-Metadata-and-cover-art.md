# Metadata and cover art

**Metadata...** in the Tools panel holds the album title, artist, year and track list. It is worth filling in even if you are only designing a label: the track list can be dropped onto the artwork as text, and the automatic layout and the disc titling both read from here.

![The Metadata dialog, with cover art fetched and a track list loaded.](img/metadata.png)

*The Metadata dialog, with cover art fetched and a track list loaded.*

## Three ways to fill it in

1. **By hand.** Add Track, type, and reorder with Move Up / Move Down. Times are optional and written as mm:ss.
2. **Lookup Track List...** searches the iTunes catalogue for the album and artist you typed, and fills in the track list, the year and the cover art. If more than one release matches you are asked which.
3. **Import from Folder...** reads an album folder's own tags - the same tag-reading a recording uses - and fills in the artist, album, year and track list from them, then looks up cover art for it.

> [!TIP]
> **Import from Folder... is usually the better source.** Those are the actual files you are about to record, with their actual tags, in the actual order - a search can return a different edition with a different track order.

## Cover art

A fetched cover is saved in two places: with the project, so it is still there next time you open it, and in the per-user gallery, so **Tools > Insert Asset...** can drop it onto a page like any other image.

> [!TIP]
> **If the cover that comes back is wrong, click it.** The preview is a button: it opens a file picker so you can point at the right sleeve yourself. Both automatic sources guess, and for a reissue, a compilation or a band with a common name they regularly guess wrong - a search has no way of knowing which pressing you are holding.

## When there is nothing good to be found

xD-Tools would rather show no cover than the wrong one. A result has to match the album title **and** the artist before it is accepted: a title on its own is not enough, because a cover version of the title track by somebody else matches that perfectly. When nothing clears the bar, the preview stays empty - which is the honest answer, and one click away from being put right.

There is one more place to look first, though. FLAC files often carry the sleeve inside them, and most rips of your own CDs do. When a search comes back with nothing usable, that picture is used instead. It is certainly the right sleeve for that release; it comes second only because it is often a smaller scan than the 600-pixel artwork a search returns. MP3 files are not read this way.

## Putting metadata onto the page

The metadata button in the Tools panel inserts any single field - album, artist, year - or the whole numbered track list, as a text layer. It can also insert the track list as **two side-by-side columns**, which is what a long list needs to fit on a J-card back panel.
