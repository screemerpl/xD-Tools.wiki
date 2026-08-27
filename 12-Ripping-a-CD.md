# Ripping a CD

**Source > Rip Audio CD...** copies an audio CD to files. It reads the disc, works out what album it is, extracts every track, and stops there - it offers to bring the album's title and track list into the project, tells you where the files went, and that is the end of it.

Recording those files is a separate step you start yourself, from **Recording > Record from Rip/Download Folder to {medium}...** - the ordinary recording window the previous chapter describes, with the same arming, the same track marks and the same titling. The two used to be one unbroken run, which meant a copy could only be had by starting a recording; a rip is worth having on its own, and the disc is in the drive now whether or not the deck is free.

> [!NOTE]
> **Ripping needs no MDRem adapter and no particular kind of project**, which is why it sits in the Source menu with nothing hidden or renamed for the medium. Only the recording that may follow needs the adapter, and only on a MiniDisc project.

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
5. Press **Rip**. When the copy finishes, xD-Tools names the folder the files went into and asks whether to bring the album's title and track list into the project.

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
> You can stop after any disc: the question offers to carry on or to keep what has been ripped so far.
