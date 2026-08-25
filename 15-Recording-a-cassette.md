# Recording a cassette

**Record CD to Cassette...**, **Record Folder to Cassette...** and Telegram's **Record from Audio Folder...** - the same three entry points the MiniDisc chapter covers - lead here instead on a cassette project, and record an album onto a compact cassette one side at a time. It is the odd one out among the recording flows, and in a way that decides everything about it: **the deck is yours to operate**. There is no adapter for a tape deck and no cable that presses its buttons, so xD-Tools plays the right tracks at the right moment and tells you, in as many words, what to press and when.

> [!NOTE]
> This needs **no MDRem adapter at all** - just an output device chosen in Window > Settings... > Cassette audio output device (its own setting, independent of MiniDisc's). The entries appear whenever the open project is a cassette one, whether or not the adapter is switched on.

![The split, the tape it was worked out for, and the instruction waiting to be acted on.](img/tape-record.png)

*The split, the tape it was worked out for, and the instruction waiting to be acted on.*

## Choosing the tape

A stated length is both sides together: a C60 is thirty minutes a side, not sixty. Pick the cassette you actually have from the **Cassette** box and the album is split again as you do - the Side column in the track list, and the summary underneath it, both follow immediately.

The shortest tape the album fits is pre-selected when the window opens. That is a suggestion about the album, not about your shelf: change it to whatever is in the box.

## Where the tape is turned over

xD-Tools never rearranges the running order. The only choice is which track the break falls after, and every possible break is tried: the one that leaves the two sides closest in length wins, among those that fit. Filling side A to the brim and leaving side B half empty saves no tape at all - the cassette is the same length either way - so there is nothing to be gained by it.

If nothing fits, the least-overrunning break is used anyway and the window says by how much. Running a few seconds into the run-out is your call to make, exactly as an album longer than a MiniDisc's eighty minutes is.

> [!WARNING]
> Tracks with no running time cannot be weighed, so the album is split down the middle by count and the window says so. Check that against the tape before you start.

## The ten seconds of silence

Every side of a cassette begins with leader tape - a few inches of plain plastic spliced on to take the wear of being wound around the hub. It is not magnetic, so nothing recorded onto it survives. xD-Tools therefore records **ten seconds of silence** at the start of each side before the music begins, and those ten seconds come out of what that side holds.

## Step by step, per side

1. Check the album, the artist, the year and the cover - they are what the labels will be printed from, and they freeze the moment recording starts.
2. Put the cassette in, wound to the start of the side. Press **RECORD and PAUSE together** - record-pause, armed but not yet moving - set its input to the line xD-Tools' own recording is fed through, and set the level.
3. Press the button below the track list. xD-Tools decodes the whole side up front, with a status line to show it is working rather than stuck.
4. A dialog tells you to **release Pause now** - the deck should start rolling. That click is the only confirmation there is that it really did - nothing here can see it - and it is also the moment the ten seconds of silence below start counting from, so releasing Pause promptly is what keeps the silence and the leader tape lined up.
5. Ten seconds of silence run down while the leader passes, then the side plays. xD-Tools' own player stops the instant the side's last track ends, rather than being caught afterwards - which is what keeps the first second of the next side off the end of this one.
6. Stop the deck, take the cassette out and turn it over, press **RECORD and PAUSE** again, and press the button for side B - the same release-Pause dialog waits for you there too.

> [!TIP]
> **Stop** stops xD-Tools' own playback and says so - it cannot stop the deck, which will happily go on recording silence. That is the one thing only you can do.

## Listening before you commit

The same audition player the MiniDisc and CD-burn windows have sits under the track list here too: select a track, **Play/Pause** it through the computer's own default output, drag the slider to check a passage, **Prev/Next** to step through the album. A cassette side cannot be edited afterwards any more than a MiniDisc recording can, so it is worth a listen first.

## The audio path

Out of the computer and into the deck's line inputs, as an ordinary analogue recording. Nothing in this window depends on how it gets there: the deck's input selector, its recording level and its noise reduction are all yours to set, and xD-Tools neither knows nor asks about any of them.

Set the level with the loudest passage of the album, not the first ten seconds of it. Tape distorts gradually rather than abruptly, so a little too hot is a warmer recording and a lot too hot is a muddy one.

## Afterwards

When both sides are done the album is adopted by the open project and its three pages are laid out - the inlay card and a label for each side, split exactly where the recording was. The tape you chose is saved with the project, so the labels and the recording can never disagree about where side B starts.

![The inlay card: cover, spine, and the track list on the tuck-in flap under a heading per side.](img/tape-jcard.png)

*The inlay card: cover, spine, and the track list on the tuck-in flap under a heading per side.*

The **shell labels** are the other two pages, and they are cut with a round hole for each reel hub - the deck's spindles come up through them, so a label without them would be stuck over the drive. The sleeve goes across the whole sticker, washed out so the text over it stays readable, and the holes are punched through it. The side letter sits between them; that side's tracks run along the bottom, numbered from one so they agree with the deck's own counter.

![A shell label: the sleeve, the holes the reels turn in, and this side's tracks.](img/tape-label.png)

*A shell label: the sleeve, the holes the reels turn in, and this side's tracks.*

In **File > Print...** the two shell labels share one sheet - they are the same sticker printed twice, cut at the same time and stuck on opposite faces of one tape - and the inlay card, four times the size, takes the next sheet.

![Both stickers on one sheet, with the inlay on the sheet after it.](img/tape-print.png)

*Both stickers on one sheet, with the inlay on the sheet after it.*
