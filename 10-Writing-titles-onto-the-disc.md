# Writing titles onto the disc

**Metadata... > Upload Tracklist** writes the disc title and every track name onto the MiniDisc itself. The disc title is assembled as `Artist - Album (Year)`, skipping whatever is not filled in.

![Everything is shown before anything is written.](img/upload.png)

*Everything is shown before anything is written.*

## Before it starts

The list is exactly what will be written, already converted. Read it: this is the only chance to notice a title that came out wrong, because afterwards nothing can tell you what actually landed on the disc.

## It is slow, and that is the deck

The deck accepts about three and a half keypresses per second, and every character is its own infrared frame. A full album takes three to four minutes. The original Sony remote was no faster - contemporary reviews complained about it. The point is that you type on a real keyboard and walk away.

| Job | Roughly |
| --- | --- |
| One track title, on a disc with old titles to clear | about 25 s |
| One track title, on a freshly recorded disc | about 12 s |
| A whole album, clearing first | 3 to 4 minutes |

## Erase existing titles first

Clearing the old title is the single slowest part of writing a new one and roughly doubles the total time. It is on by default because leaving it off over an existing title leaves the old text behind, with the new text running into it.

> [!TIP]
> **Turn it off on a disc you just recorded.** There is nothing there to erase, and it very nearly halves the wait. The recording flow turns it off for you.

Because the old title cannot be read back, clearing deliberately overshoots: it sends more delete presses than the new title could possibly need. Extra deletes on an empty field cost nothing.

## Titles are converted to plain ASCII

MiniDisc decks only display characters 0x20 to 0x7E. Accented letters lose their marks - `Zazolc gesla jazn` - and anything with no Latin equivalent at all is dropped. The dialog lists the dropped characters before writing anything.

> [!NOTE]
> **Japanese titles do not work**, even though MiniDisc is a Japanese format. The deck's own katakana is reachable only through its native entry method - the CHAR key plus the jog dial - which is a different input path entirely and takes ten seconds a character. Transliterate instead.

## Eject when it finishes

> [!WARNING]
> **A deck holds edited titles in volatile memory until the disc is ejected.** Pull the power first and everything you just wrote is gone. The dialog offers to eject for you when it is done - say yes.

## Tracks above 25

The remote itself has number keys only up to 25, but the adapter types a higher number in rather than pressing one key, so tracks 26 to 99 are written like any other. The deck's number field commits on the second digit, so a track past 99 cannot be selected at all - those titles are listed as skipped rather than silently dropped, and only an LP4 disc ever gets that long.
