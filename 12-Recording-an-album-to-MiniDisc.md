# Recording an album to MiniDisc

Recording to MiniDisc is one shared window reached from two starting points - **Record Folder to MiniDisc...** for an album you point at yourself, and **Record from Rip/Download Folder to MiniDisc...** for whatever a CD rip or a Telegram download has left in the audio folder. This chapter covers what happens once you are in it, whichever door got you there: it arms the deck, plays the album through xD-Tools' own audio engine, watches it to the end, writes the titles, and lays out both labels from the album's own artwork.

> [!NOTE]
> **This needs the MDRem adapter, and the entries only appear once it is enabled in Window > Settings...** The adapter is what puts the deck into record and what marks the tracks. Without one, recording means pressing record on the deck yourself and letting its own LEVEL-SYNC decide where the tracks begin - xD-Tools has no part in that.

## Setting up

1. Connect the computer's **S/PDIF** output - optical or coaxial - to the deck's digital input. This carries the audio; the USB link carries only commands.
2. Choose that output in **Window > Settings... > MiniDisc audio output device** - see the MDRem chapter. Nothing needs configuring on the source files themselves.
3. Put a blank or erasable disc in the deck, tab closed, and set the recording mode (SP or LP2) **on the deck** - xD-Tools cannot read or change it.
4. Turn **LEVEL-SYNC off** on the deck. See below.
5. Aim the adapter at the deck's remote sensor and leave it there.

## The format going into the deck

A MiniDisc is 44.1 kHz, 16-bit stereo, and the deck's digital input expects to be fed exactly that. xD-Tools converts every file automatically, whatever its own rate or bit depth - a 96 kHz or 24-bit download included - so there is nothing to set up on the source side. The conversion is not a plain truncation either: it resamples with the same high-quality resampler the CD-R burn path uses, and dithers the result down to 16 bits with a noise-shaped dither, rather than leaving that rounding to whatever happens to be downstream of the sound card.

## Analogue instead, if you have to

The deck's **analogue** line inputs work too, and xD-Tools drives the recording exactly the same way - it presses the deck's keys, which does not depend on how the audio arrives. **The quality is considerably worse**, though, and unavoidably so: the sound leaves the sound card as analogue and is digitised again by the deck, so it picks up two extra conversions and whatever noise the card's output stage adds, before ATRAC has even started. Use S/PDIF whenever the deck has it.

Going analogue also means setting the deck's input selector to analogue and its recording level by hand - a digital input has neither to worry about.

![The playlist as it will be recorded, in that order.](img/record.png)

*The playlist as it will be recorded, in that order.*

## What the window shows

The album, artist and year the disc will be titled with, the cover art it will be labelled with, and the track list - all of it editable. **This is the last place to correct any of it**: once the recording has run, those titles are already on the disc. The cover is looked up as the window opens rather than when the album ends, for the same reason. Everything freezes the moment recording starts.

Fill in the **Artist** column only when the tracks are by different performers. On an ordinary album it stays empty; on a compilation it is what tells xD-Tools the disc is one.

## Listening before you commit

Select a track and the small transport bar under the list lets you **Play/Pause** it through the computer's own default output - not the recording sink above, so it works even when that is a digital feed with nothing else listening on it. Drag the slider to check a particular passage, and **Prev/Next** step through the album without going back to the list. It is there to catch a wrong file or a bad edit before forty minutes goes down onto the disc, not to audition the whole album end to end.

The player switches off while a recording is actually running - it plays through the computer's default output, which may be the very device feeding the deck.

## What happens

1. xD-Tools shows the playlist and its total time, and warns if it will not fit on an 80-minute disc in SP.
2. It decodes, resamples and dithers the whole disc up front - see above - applying the **Recording gain** setting to leave the deck some headroom.
3. It tells the deck to start recording, then **asks you to confirm the deck really is in record-pause**. It cannot check, and getting this wrong means playing a whole album into a deck that is not recording and finding out forty minutes later.
4. It releases the pause, and a moment later starts playback - in that order, so the deck is already running when the first note arrives.
5. Recording runs. You can watch which track is going down and how much is left. Stop stops both ends.
6. When the album ends it offers to write the titles, taken from the playlist itself.
7. Finally the album, artist, year and track list become the project's metadata, cover art is looked up, and **the project's pages lay themselves out**, each on the template it already has.

> [!WARNING]
> That last step **replaces whatever was on the pages it builds**. After a recording it does not ask - you have just sat through several prompts and watched an album go down in real time, and one more would be noise.

## Track marks: the important part

A CD player tells the deck where the tracks are, in the S/PDIF subcode. **A computer does not.** Left to itself the deck falls back on LEVEL-SYNC: it starts a new track whenever the sound drops to silence and comes back.

That fails on any album where one song runs into the next. Two songs with no gap between them are recorded as one long track, and no amount of editing afterwards makes that pleasant.

So xD-Tools sends a track mark itself, at the exact sample its own player crosses from one track's audio into the next - that is the **Mark tracks through the adapter** checkbox, and it should stay ticked.

> [!WARNING]
> **Turn LEVEL-SYNC off on the deck when you use it.** Running both marks the same boundary twice, a fraction of a second apart, and leaves a sliver of a track stranded between them. They fight; they do not co-operate.

## Recording mode and length

An MD holds 80 minutes in SP. xD-Tools warns when the playlist is longer than that, but it can only warn - LP2 and LP4 have to be set on the deck itself, and there is no way to read back which mode it is in.

## An album that takes more than one disc

A double album does not fit on a MiniDisc, and a MiniDisc cannot be turned over the way a cassette can. **Record across several discs** records it a disc at a time instead: one disc, its titles, eject, the next blank, and so on.

Tick it and the track list gains a **Disc** column showing where the album is cut, with a line underneath saying how full each disc ends up. **One disc holds** is the number that decides it - 80 minutes in SP, 160 in LP2. xD-Tools cannot read which mode the deck is in, so that number is yours to state.

1. Each disc is recorded exactly as a single one is: armed, confirmed, played, marked.
2. **Two seconds after the last track of that disc, the titles go out by themselves** - no question, no button. Nobody sits through forty minutes of album, and a MiniDisc keeps an edited title list in memory only until the disc is ejected.
3. The disc is ejected, and xD-Tools asks you to put the next blank one in.
4. The last disc finishes the same way and the run ends.

> [!NOTE]
> Each disc is titled with the album's name and **[1/2]**, **[2/2]** after it. Two discs of one album titled identically are two discs nobody can tell apart on a shelf. The tracks on each are numbered from one, which is how the deck numbers them anyway.

> [!WARNING]
> The preview that Upload Tracklist normally shows is given up here - there is nobody at the machine to read it. That is why every title, and every character the deck cannot show, is on screen in this window **before** the first note plays.

## Where the album is cut, and in what order

xD-Tools puts the playlist into the album's own order as the window opens: by disc number first, then by track number, both read from the files themselves. A two-disc set kept as one folder arrives interleaved, because both discs number their tracks from one - this is what puts it right before anything plays.

If the files say how many discs there are, the splits are placed where they say and the option is ticked for you. Otherwise the album is divided as evenly as its running order allows, into the fewest discs that fit.

- **Move Up** / **Move Down** change the order the album is recorded in.
- **Start Disc Here** makes the selected track the first of a new disc; pressed again on the same track, it takes that split away.
- **Split Automatically** throws away the splits you placed and works them out again.
