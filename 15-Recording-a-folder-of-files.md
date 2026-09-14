# Recording a folder of files

**Recording > Record Folder to {medium}...** records an album you already have on disk - onto a MiniDisc, a cassette, or a CD-R, whichever the open project is for. Point it at the folder it is in and xD-Tools reads the files' own tags directly, then hands over to the recording flow you already know from the previous chapters - the same arming, the same track marks, the same titling (or, on a CD project, straight to burning).

> [!NOTE]
> **Recording needs the MDRem adapter on a MiniDisc project**, and the entry only appears once it is enabled. Reading a folder does not need one; a cassette or a CD-R needs no adapter at all, on this entry or any other.

![The folder read, and what xD-Tools made of the files' own tags.](img/folder-record.png)

*The folder read, and what xD-Tools made of the files' own tags.*

## Step by step

1. Press **Browse...** and choose the folder the album is in. Its files are read immediately - choosing the folder is the decision, so there is nothing further to confirm. FLAC and WAV are recognised; anything that is not one of those - artwork, a cue sheet, a log - is ignored.
2. Check the order. It comes from the filenames, compared so that `10` follows `9` rather than `1`. If it is wrong, the filenames are what to fix.
3. Check the album and artist. They are guessed from the folder's own name to start with, and whatever the files are tagged with replaces that guess as soon as the tracks are read. Type over either if both are wrong.
4. Look at what came back: the titles read out of each file's own tags, and the cover art - searched for first, and taken from inside a FLAC file itself if the search found nothing good.
5. Press **Record**.

## Where the titles come from

From the files' own tags, read directly - the same reader a recording itself uses to decode them, so nothing here can disagree with what actually plays. A file with no title tag is recorded under its filename: the honest answer, and usually a usable one.

The album and artist shown in this window are what gets written onto the disc and onto the label, so a correction is worth making before you press the button. Nothing is ever written back into your files.

## A subfolder per disc

A folder with tracks in it *is* the album, and its subfolders are left alone - a scans or bonus directory does not join the running order. Only when the folder itself holds no audio at all does xD-Tools look inside, which is what makes a two-disc album kept as `CD1` and `CD2` come out in disc order.
