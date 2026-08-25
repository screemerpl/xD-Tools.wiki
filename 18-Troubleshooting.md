# Troubleshooting

## The deck ignores everything

1. **Check the adapter is alive.** Its status LED should be green. Purple means the firmware could not start the hardware at all.
2. **Check it is transmitting.** Point the adapter's LED at a phone camera - infrared shows up as a violet-white dot. The firmware's `BEAM` command lights it steadily for two seconds, which is long enough to see; a single command is 45 ms and invisible.
3. **Check the aim and the distance.** The working range is roughly 20-30 cm, straight at the deck's remote sensor. If you need to be closer than that, the LED current is too low - see the Rd note in the MDRem chapter.
4. **Check the port.** Window > Settings... > Detect. If nothing answers, the adapter is not enumerating - try a different cable.

## "Not connected" in the remote window

Something else already has the serial port open. Only one program can hold it at a time - close the other xD-Tools window, dialog, or terminal that is using it.

## The new title has the old one stuck on the end

**Erase existing titles first** was unticked, or the old title was longer than the clearing allowed for. Run the upload again with it ticked.

## Two songs ended up as one track

They run into each other with no silence between them, and LEVEL-SYNC had nothing to hear. Record again with **Mark tracks through the adapter** ticked and LEVEL-SYNC off on the deck.

## Every track got the same title

This was a real bug and is fixed, but the underlying deck behaviour is worth knowing: the deck is a state machine with no way to ask it anything, and a track number sent while it is paused does not take. That is why the titling sequence sends **Stop** first - it puts the deck in a known state instead of assuming one.

## Nothing was saved to the disc

Titles live in the deck's memory until the disc is ejected. Eject it.

## No sound, recording or previewing

**Recording**: check **Window > Settings...** has the right device chosen for the medium you are recording to - MiniDisc and cassette each keep their own, and a device that has since been unplugged shows as **(not connected)** rather than being silently swapped for another one. **Previewing**: the audition player always plays through whatever the operating system currently considers its own default output, regardless of the recording device setting above - check that is the speakers or headphones you expect.

## The printed label is the wrong size

Check the printer is not scaling to fit - it must print at 100%. If the canvas itself looks the wrong physical size on screen, that is **Screen DPI** in Window > Settings..., which affects the display only, not the export.
