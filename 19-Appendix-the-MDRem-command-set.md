# Appendix: the MDRem command set

The adapter speaks plain text over its virtual serial port at 115200 baud. Every command answers with a single line - `OK`, `PONG`, or `ERR <reason>` - so a program can parse the reply without knowing the command. Lines beginning with `;` are diagnostics.

xD-Tools drives all of this for you. It is documented here for anyone wanting to talk to the adapter directly, from a terminal or their own script.

| Command | Does |
| --- | --- |
| `PING` | Answers `PONG`. This is how the adapter is identified. |
| `HELP` | Lists the commands. |
| `KEY <name>` | Reports a key's code and bit count. Sends nothing. |
| `SEND <name>` | Sends a named key, or a single character. |
| `RAW <hex> [bits]` | Sends an arbitrary code. `bits` defaults to 20. |
| `DUMP <hex> [bits]` | Prints the mark/space timings. Sends nothing. |
| `TITLEDISC <text>` | Writes the disc title. |
| `TITLETRACK <n> <text>` | Writes track n's title. |
| `TIMING ...` | Adjusts the timings - including `TIMING COUNT`, the number of delete presses used to clear a title. |
| `SELFTEST` | Checks the carrier. Needs a jumper from GPIO12 to GPIO13. |
| `GPIOTEST` | Continuity test for that jumper alone. |
| `BEAM [ms]` | Steady carrier, 2000 ms by default - visible in a phone camera. |
| `BLINK [cycles]` | The same, blinking, which is easier to spot. |

> [!NOTE]
> `SEND A` and `SEND a` are **different codes**. Single characters are case-sensitive on purpose; key names are not.

## How the protocol works

Sony SIRC: a 40 kHz carrier at roughly one-third duty, bits sent least-significant first, a 2400 microsecond start mark, and frames repeating every 45 ms. A '1' is a 1200 microsecond mark, a '0' is 600. Like a real remote, each keypress is sent three times.

The character codes are 20-bit, `0x61D00` with the ASCII value in the low byte - the RM-D10P's own keyboard protocol. The deck's own function keys (Play, Stop, Record, Enter) are **12-bit** codes from a different block. Sending those as 20-bit produces a completely different frame and the deck ignores it.

## Things that were tried and do not work

- **Katakana.** The obvious theory - that the character codes are `0x61D00` plus a JIS X 0201 byte, which would put half-width katakana in the unused upper half - was tested against a real deck and refuted. A control 'A' appeared; none of the katakana codes did anything.
- **Delete outside name-edit mode.** On a paused track it does nothing at all. Titles can only be cleared after Name.
- **Holding a key down to clear faster.** The deck's auto-repeat clears four characters in 1.09 s - 272 ms each - against 285 ms for individual presses. About three and a half edit operations per second is a hard ceiling.
