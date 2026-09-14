# The MDRem adapter

MDRem is a Waveshare RP2040-Zero board with an infrared LED on it, running firmware that emulates a **Sony RM-D10P** - the keyboard remote Sony sold in the mid-nineties for typing titles onto MiniDiscs. It appears on the computer as an ordinary serial port.

## The hardware

| Pin | Role |
| --- | --- |
| GPIO12 | Infrared output, into the transistor's base resistor. |
| GPIO13 | Input, used only by the firmware's `SELFTEST` self-check. |
| GPIO16 | The board's own RGB status LED. |

The LED is driven by an NPN transistor as a low-side switch, because tens of milliamps cannot be pulled through a GPIO pin directly. Power comes from VBUS, not the 3.3 V regulator.

![The output stage: S9014, Rb = 470 ohm, Rd = 47 ohm (about 72 mA).](img/ir-circuit.png)

*The output stage: S9014, Rb = 470 ohm, Rd = 47 ohm (about 72 mA).*

> [!TIP]
> **If the range is poor, look at Rd first.** At 100 ohm (about 34 mA) the deck had to be within a centimetre or two and aimed precisely; at 47 ohm it works from a comfortable 20-30 cm. Do not go below about 33 ohm - 100 mA is the S9014's limit.

## The status LED

| Colour | Meaning |
| --- | --- |
| White | Starting up. |
| Green | Ready; the last command succeeded. |
| Blue | Transmitting infrared. |
| Red | The last command failed. Stays lit until something succeeds. |
| Purple | Hardware initialisation failed - the adapter is not working. |

## Turning it on in xD-Tools

**Window > Settings...**, tick **Enable MDRem IR remote adapter**, and choose the serial port.

![Window > Settings. Five groups, listed down the left; MDRem lives on MiniDisc Recording, alongside NetMD (see its own chapter).](img/settings.png)

*Window > Settings. Five groups, listed down the left; MDRem lives on MiniDisc Recording, alongside NetMD (see its own chapter).*

Settings is one window with its groups listed down the left: **General** (DPI values and the experimental-features flag), **Audio** (output devices and recording gain), **MiniDisc Recording** (MDRem and NetMD, covered here and in the NetMD chapter), **CD** (the rip folder), and **Telegram** (the bot account, its own chapter). Whichever group is on screen, **OK** saves all of them.

**Detect** asks every serial port on the machine whether an MDRem answers on it. It has to work that way: the board reports the USB ID `2E8A:0003`, which is also its own bootloader's and other Waveshare boards', so the only reliable identification is the device replying to a `PING`.

Three things appear once the checkbox is ticked: **Upload Tracklist** in the Metadata dialog, **Remote...** on the Window menu, and the MiniDisc entries in **Recording** - Record Folder to MiniDisc and Record from Rip/Download Folder to MiniDisc, both of which need the adapter to arm the deck. **Source > Rip Audio CD...** is not among them: ripping ends at files on disk and never touches the deck. NetMD, switched on instead, brings the same three back - the menu entries themselves do not change, only which window they open (see the NetMD chapter).

> [!NOTE]
> **MiniDisc audio output device** and **Cassette audio output device**, on the **Audio** page rather than here, are deliberately *not* tied to the checkbox - a cassette needs an output device whether or not the adapter is enabled, since nothing about recording onto one goes through MDRem at all. Each keeps its own choice, because a digital S/PDIF feed for one deck and an analogue line-out for the other are routinely different physical outputs. **Recording gain** (default -5 dB) backs the output level off a little before it leaves the computer, so a hot digital source has no chance to clip on the way in; it does not affect the audition player below.
