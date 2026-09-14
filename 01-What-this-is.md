# What this is

xD-Tools is a desktop workbench for retro music media: MiniDisc, CD-R and compact cassette. (The x stands in for M or C - which began as a joke and turned out to be the description.) It started as a label designer and grew into a handful of tools that share one project file:

- **Design** the labels: a MiniDisc's sticker and J-card, a CD's ring label and case inserts, or a cassette's inlay card and a sticker for each side - and export them ready to print and cut.
- **Record** a whole album onto a MiniDisc, from a CD or a folder of files, with a proper track mark at every song.
- **Burn** an audio CD-R from a folder of files, with CD-Text titles.
- **Record a cassette** side by side, with the album split where it fits and the deck left to you - xD-Tools says what to press.
- **Title** a MiniDisc: write the album name and every track name onto the disc itself, so the deck's own display shows them.
- **Drive the deck** from a software remote - transport, track numbers, play modes.

**Which medium a project is for is chosen once, when you create it**, and everything follows from that: which templates you are offered, what the second page is called, and which entries the Recording menu shows. A MiniDisc project is never offered CD burning, and a CD project is never offered the deck's remote.

The first of those needs nothing but the computer. The other three need a way to drive the deck, and there are two: **MDRem**, a small RP2040 board that pretends to be a Sony RM-D10P infrared remote and plugs into USB, or **NetMD**, if the deck itself has a USB port and speaks it - its own chapter covers what that buys you. Everything either one needs is optional and switched off until you turn it on.

![What talks to what: commands over USB, keys over infrared, audio over S/PDIF.](img/signal-chain.png)

*What talks to what: commands over USB, keys over infrared, audio over S/PDIF.*

Three separate links, and it is worth being clear about which carries what - this is MDRem's picture specifically. The USB cable carries commands and nothing else - no audio ever travels over it. The infrared beam carries keypresses, exactly as a handheld remote would. The audio takes the third path entirely, over S/PDIF, and is needed only when recording.

> [!NOTE]
> **NetMD's own picture is simpler: one USB cable carries everything** - commands, titles and the audio itself, in every recording mode. See the NetMD chapter.

## What you need

| For | You need |
| --- | --- |
| Designing and printing | xD-Tools, a printer, and - for cutting - a Cricut machine or a steady hand with scissors. |
| Titling a disc (MDRem) | An MDRem adapter on a USB port, and a Sony MiniDisc deck it can be aimed at. |
| Recording an album (MDRem) | The above, plus a digital (S/PDIF) cable from the computer to the deck - or an analogue one, at a real cost in quality. No other software: xD-Tools plays the album itself. |
| Everything, over NetMD instead | A MiniDisc deck with NetMD support and its own USB cable - nothing else. See the NetMD chapter for what it can and cannot do that MDRem can. |

> [!NOTE]
> Everything in this manual was worked out against a **Sony MDS-JE480**. Other Sony decks that accept the RM-D10P keyboard protocol should behave the same way, but the timings in particular were measured on that one.

## One thing to understand up front

The deck cannot answer. Infrared only travels one way, and this model's Control A1 bus is not connected inside. So xD-Tools can send a command, but it can never find out whether the deck did it.

That shapes the whole MDRem half of the program: it shows you exactly what it is about to do before it does it, it errs on the side of doing too much rather than too little (clearing an old title with more keypresses than can possibly be needed), and when it reports success it means "everything was sent", never "the disc now says this". Check the deck's display yourself.
