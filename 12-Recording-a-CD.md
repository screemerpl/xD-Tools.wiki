# Recording a CD

**Recording > Record CD to {medium}...** copies an audio CD, then records what it copied - onto a MiniDisc or a cassette, whichever the open project is for. It reads the disc, works out what album it is, extracts every track to a file, and once ripping finishes asks whether to **Record Now** or **Just Metadata** - the second brings the album's title and track list into the project without recording anything, for whoever wants the label right without a deck to hand right now. Recording Now hands the ripped files straight to the recording window you already know from the previous chapter - the same arming, the same track marks, the same titling.

> [!NOTE]
> **Recording needs the MDRem adapter**, and the entry only appears once it is enabled - reading a CD does not need it, but choosing Record Now does. **Just Metadata never needs the adapter at all**, which is why the entry stays available on a cassette project too, adapter or not.

## Why it copies the disc first

A drive can play a CD directly, and letting a recording read it in real time would be simpler. But then a scratch stumbled over at minute 31 lands directly on the MiniDisc, with nothing to fall back on - and a MiniDisc recording is not something you can patch afterwards.

Copying first moves every read error to a point where it costs a re-read and nothing else. xD-Tools uses **cdparanoia** for this, built precisely to keep working at a damaged disc until it gets the audio right, and **flac** to store the result. Both ship with xD-Tools; there is nothing to install.

![The disc read, identified, and ready to copy.](img/cd-rip.png)

*The disc read, identified, and ready to copy.*

## Step by step

1. Put the CD in the drive and choose the drive from the list. **Refresh** looks again if you plugged one in after opening the window.
2. Press **Read Disc**. xD-Tools reads the table of contents and looks the disc up on MusicBrainz, which identifies it from the lengths of its tracks - a CD carries no text of its own.
3. Check what came back. If several pressings match, pick the right one from **Release**; the track titles and the cover art change with it.
4. Correct anything wrong. The titles are editable, and they are what gets written into the files and later onto the MiniDisc.
5. Press **Rip and Record**, then choose **Record Now** or **Just Metadata** once the copy finishes.

> [!NOTE]
> A disc that is not in MusicBrainz - anything home-burned, and plenty of obscure releases - simply comes back with numbered placeholder titles for you to type over. Nothing else about the process changes.

## How long it takes

Expect roughly **fifteen minutes for a full album**, about three times faster than playing it. That is cdparanoia being careful, and it is the price of the error correction that made copying worth doing in the first place. The recording itself then takes as long as the album does, because it happens in real time.

## When the disc is a compilation

A mixtape is not an album, and treating it like one goes wrong in visible ways: the disc gets named after whichever track happened to be first, the J-card credits one performer for twelve, and a cover art search returns some unrelated record's sleeve.

So xD-Tools checks. If most of the tracks cannot be attributed to a single artist, it credits the disc to **Various Artists**, names it `Mixtape` unless the release has a name of its own, prints each performer beside their track on the J-card, and **draws a cover from the track list** instead of looking one up.

Fill in the **Artist** column yourself when you know a disc is a compilation and MusicBrainz did not say so - that column is what the check reads.

> [!NOTE]
> An album with a guest feature on one track is **not** a compilation, and is not treated as one. The test is whether most tracks belong to the same artist, not whether the credits vary at all.

The same applies to a folder of files recorded directly ("Recording a folder of files"): a folder of unrelated tracks is recognised the same way, with the same result.

## Where the copied files go

Into **Documents\XDProjects\Audio** by default, one folder per album - the same folder Telegram bot downloads land in (its own chapter), since both are raw material for a recording rather than a music collection. It is created if it is not there, and **Window > Settings... > CD rip folder** can point it somewhere else.

Ripped files are **never deleted automatically**, by this or anything else in xD-Tools - not when a recording finishes, not to make room for a later rip. What accumulates there is yours to clear out by hand, whenever and however you like.

## A set of several CDs

**Rip several discs as one album** copies a boxed set as one album rather than as two unrelated ones. Each disc is read, identified and ripped on its own, and xD-Tools then asks for the next.

- They all land in **one folder**, the one the first disc made. A later disc is often identified under a title of its own - "... [Disc 2]" - and a folder per disc would be two albums.
- The album, artist and year stay the ones from the first disc. The **titles** are each disc's own, which is what the lookup is for.
- Every file is tagged with the disc it came from, and carries that number in its name. That is what lets everything afterwards - the playlist, a recording, a burn - put the set back in its own order.
- When you stop adding discs, the recording that follows records the whole set at once.

> [!NOTE]
> You can stop after any disc: the question offers to carry on or to record what has been ripped so far.
