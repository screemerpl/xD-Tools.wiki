# NetMD: driving a deck over USB

**NetMD** is the second way to drive a deck, and it works differently enough from MDRem that it gets its own chapter rather than a footnote in the others. If your deck has a USB port and speaks NetMD, this is very likely the one to use: one cable does everything - recording, titling, transport control - and the deck actually answers back, which MDRem's infrared can never do.

|  | MDRem | NetMD |
| --- | --- | --- |
| Connection | Infrared, one-way | USB, both ways |
| Recording | Plays the album in real time over S/PDIF | Sends each track as a file, faster than real time in LP2/LP4 |
| Titling | A separate pass, typed key by key | Goes out with the track's own audio, in one step |
| Confirmation | "Sent", never "Done" - the deck cannot answer | The deck reports success or failure for every command |

> [!NOTE]
> **Nothing in this chapter has been tested against real NetMD hardware.** Every command is exactly what `netmdcli` (the bundled command-line tool this app drives) documents, but there is no deck here to confirm it against. If something in this chapter turns out to behave differently on your deck, that is the first place to look.

## Turning it on in Settings

**Window > Settings...**, group **MiniDisc Recording**, tick **Use a NetMD USB cable**.

![The MiniDisc Recording group. Ticking NetMD switches MDRem off, and shows so on screen rather than only on OK.](img/settings-minidisc.png)

*The MiniDisc Recording group. Ticking NetMD switches MDRem off, and shows so on screen rather than only on OK.*

**MDRem and NetMD are mutually exclusive** - a recording has to know which machine it is driving before it starts, so ticking one switches the other off. **NetMD deck** remembers which deck answered a **Detect**, useful mainly as a note to yourself: `netmdcli` always talks to the first NetMD device it finds and has no way to address a second one, so with two decks plugged in this cannot redirect anything.

**Recording mode** is SP, LP2 or LP4, and decides how much fits on a disc (80, 160 or 320 minutes) - the same three modes a MiniDisc has always had. Unlike MDRem, which has no way to ask the deck what mode it is set to, NetMD is *told* the mode here, so every figure this app shows for "how much fits" is exact rather than a guess.

> [!NOTE]
> **A deck bound to Sony's own Windows driver looks exactly like no deck at all.** `netmdcli` needs a libusb-compatible driver (WinUSB) - install one with a tool like Zadig if Detect finds nothing despite the deck being plugged in and switched on.

## Recording an album

**Recording > Record Folder to MiniDisc...** and **Record from Rip/Download Folder to MiniDisc...** open the same NetMD recording window either way, once NetMD is switched on - the menu entries do not change name or move, they simply drive a different window underneath.

![Recording over NetMD. Nothing here plays in real time, so there is no arming step and no lead-in to wait through.](img/netmd-record.png)

*Recording over NetMD. Nothing here plays in real time, so there is no arming step and no lead-in to wait through.*

The track table, the cover art, and reordering and splitting an album across several discs all work exactly as they do for MDRem - see the next chapter for those. What is different is what happens once **Start Recording** is pressed: every track is decoded to a plain WAV file and handed to `netmdcli`'s own `send` command, one at a time, each already carrying its track title. Once the last track is sent, the disc's own title goes out the same way.

**Every recording mode goes out over the USB cable - including SP.** MDRem's SP recording has to play the album through a real optical cable in real time, because the adapter cannot move audio at all; NetMD's own `send` command accepts plain, unencoded PCM audio directly over USB, which *is* what SP already is, so it needs no different cable or encoding step from LP2/LP4. One cable, every mode, no cable to plug in wrong.

> [!NOTE]
> Because the title goes out with the audio, there is no separate titling pass to catch a character the deck cannot show - it is shown, and confirmed, before the recording starts, the same promise Upload Tracklist and CD-Text both already make.

## The NetMD remote

**Window > Remote Control...** and the startup screen's own **Remote...** button open whichever remote fits the machine currently switched on - MDRem's button grid, or this one, automatically. There is no separate menu entry to remember.

![NetMD's own remote. Every button reports what actually happened, since the deck answers.](img/netmd-remote.png)

*NetMD's own remote. Every button reports what actually happened, since the deck answers.*

Far smaller than MDRem's own remote, and deliberately so: a NetMD title is never typed key by key, so there is nothing here resembling MDRem's Titling or Typing groups. **Transport** covers Play, Pause, Stop, fast-forward, rewind, Next, Previous and Restart; **Play a Track** jumps straight to a track number (up to 99, not the physical remote's 25); **Play Mode** sets Single, Repeat or Shuffle.

> [!NOTE]
> **There is no Eject button.** `netmdcli` has no `eject` command at all - confirmed against its own `--help` output, not assumed. Eject the disc from the deck's own front panel.

## Writing titles only

**Metadata... > Upload Tracklist** works the same way it does for MDRem - see the earlier chapter - except that with NetMD switched on it reads the disc first, so a title for a track the disc does not actually have is skipped and named rather than written into nothing, and every command's success is known rather than assumed.

## Erasing a disc

**Erase MiniDisc...**, the same button in the same place as MDRem's own, sends `netmdcli`'s `erase force` directly - one command, confirmed once, rather than MDRem's blind five-key sequence. `force` is required by `netmdcli` itself, for the same reason MDRem's own sequence exists: without it, the tool would be the one asking a question nothing here can answer.
