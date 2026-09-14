# Erasing a disc

**Erase MiniDisc...**, a button on the MiniDisc recording window rather than its own menu entry, clears the disc in the deck - erasing the wrong disc is most likely to come up right before recording onto it, which is where the button now lives.

> [!WARNING]
> There is no undo, and xD-Tools cannot see the result. Make sure the disc in the deck is the one you mean, and that its write-protect tab is closed.

## A fixed sequence, behind one confirmation

**Erase Disc** sends **Stop, Erase, Enter, Enter, Eject** over infrared, each key paced a quarter-second behind the last so the deck has time to actually act on one before the next arrives, with nothing further asked once you confirm. This exact sequence - two Enters, then an unconditional Eject - is what was confirmed to work on one real deck; xD-Tools cannot read the display to check how many a different model wants, so if yours needs something else, erase it from its own front panel instead.

![One confirmation, then the sequence runs on its own.](img/erase.png)

*One confirmation, then the sequence runs on its own.*

> [!NOTE]
> As with titling, an erase lives in the deck's memory until the disc is ejected - which is why Eject is the last key in the sequence rather than a separate step to remember.
