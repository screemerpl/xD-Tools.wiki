# Burning an audio CD

On a CD project, **Recording > Record Folder to CD...** - the same entry "Recording a folder of files" covers for MiniDisc and cassette - writes a real Red Book audio CD-R instead: the kind any CD player will play, from a folder of files you already have. No infrared adapter is involved: this is the drive's job, so it stays available even with MDRem switched off.

![The burn window: what will be written, and what it will be called.](img/burn.png)

*The burn window: what will be written, and what it will be called.*

## What the window shows

The album's name, artist and year, an editable title and artist per track, and a cover you can click to replace - the same window the recording flow uses, and the same rule: **what is on screen when you press Burn is what gets written**, both onto the disc as CD-Text and into the project you design the label from.

The line under the track list gives the album's length against what the disc holds. The **Status** column is the part worth reading before you press anything.

Select a track and the transport bar under the list plays it through the computer's own default output, with a seek slider and Prev/Next - the same audition player the MiniDisc and cassette recording windows have, worth a listen before a disc that cannot be rewritten gets committed.

## Why a track can refuse to be burned

A CD holds 44.1 kHz, 16-bit, stereo audio and nothing else. Two Red Book rules can stop a burn outright, and the window says so per track rather than letting you find out on playback:

- a track shorter than **four seconds**, which some players will not play;
- more than **99 tracks**, or an album longer than the disc.

> [!NOTE]
> A file that is merely at the wrong rate is not a refusal. A 48 kHz / 24-bit download - which is what most of them are - says "will be converted to 44100 Hz / 16-bit" and is resampled and dithered on the way to the disc by xD-Tools' own audio engine. The conversion happens in a scratch folder; your own files are never touched.

## Titles on the disc: CD-Text

The album and track names are written onto the CD as CD-Text, which players that support it will show. It carries plain ASCII, so accented letters lose their marks the same way MiniDisc titles do - and anything with no equivalent at all is listed in the window **before** you burn, rather than quietly dropped.

## Simulate first, if you like

**Simulate only** runs the whole sequence with the laser off. It takes as long as a real burn and proves the drive, the speed and the files, without spending a disc. Worth doing once on a new drive.

> [!WARNING]
> A CD-R cannot be rewritten. Once writing starts, the disc is either finished or wasted - which is why the window asks before starting, and asks again if you press Stop while the laser is on. Stopping during the earlier "Preparing audio" stage costs nothing at all.

## The label, afterwards

When the burn finishes, the album's details are offered to the open project if it is a CD one. Say yes and the Tools panel's automatic layout has everything it needs: the cover, the artist, the year and the track list.

![The disc label: the cover lightened across the ring, with the hub cut out and the Digital Audio mark at the foot.](img/cd-label.png)

*The disc label: the cover lightened across the ring, with the hub cut out and the Digital Audio mark at the foot.*

![The folded slim-case insert: cover on the right panel, track list on the left. Folded down the middle, the left half shows through the back of the case.](img/cd-insert.png)

*The folded slim-case insert: cover on the right panel, track list on the left. Folded down the middle, the left half shows through the back of the case.*

## What you need

- A CD writer. It is found by asking cdrecord, not by guessing - if the **Burner** box is empty, check the drive is connected and press **Refresh**.
- A blank CD-R. A disc that already holds something cannot take a fresh burn.
- Nothing else: cdrecord is bundled on Windows, and the resampling is xD-Tools' own.

## An album that takes more than one disc

**Burn across several discs** writes a long album onto as many CD-Rs as it needs. **One disc holds** is what that depends on: 80 minutes on an ordinary blank, 74 on an older one.

The track list gains a **Disc** column showing where the album is cut, and the summary gives each disc's own length. Every disc is measured against the disc it goes on - the album overrunning is the point - so the Burn button stays off until each of them fits.

1. Each disc is written and then ejected, whatever **Eject when finished** says: the tray has to open for the next blank to go in.
2. xD-Tools asks you to put that blank in, and writes the next disc.
3. You can stop at any of those questions; the discs already written are finished.

> [!NOTE]
> Each disc's CD-Text carries the album's name with **[1/2]**, **[2/2]** after it, for the same reason MiniDisc titles do.

Where the cut falls comes from the files when they say - a ripped boxed set carries its disc numbers, and those are honoured rather than balanced over. The same four buttons as the recording window are here too: **Move Up**, **Move Down**, **Start Disc Here** and **Split Automatically**.
