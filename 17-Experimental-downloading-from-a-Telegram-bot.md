# Experimental: downloading from a Telegram bot

> [!WARNING]
> Everything in this chapter is **experimental** and hidden until you ask for it. It works, but it is newer and less exercised than the rest of the program, and the way it is presented may still change.

xD-Tools can hold a conversation with a Telegram bot **you run yourself**, download the files it sends, and hand the result to Record Folder to MiniDisc - so a download becomes a recorded, titled disc without leaving the program.

> [!WARNING]
> This is for a bot you control. Downloading albums from a public bot that redistributes music without the rights holder's permission is not what this is for, and owning the CD does not make it legal - that covers copying your own disc, not taking a copy from a stranger.

## Turning it on

**Window > Settings** has a **Show experimental features** checkbox. Tick it and an **Experimental** menu appears in the menu bar; untick it and the menu disappears again. Nothing behind it runs while it is off.

![Experimental > Experimental Settings. Experimental features keep their own settings window.](img/experimental-settings.png)

*Experimental > Experimental Settings. Experimental features keep their own settings window.*

**Experimental > Experimental Settings...** is where the bot lives. **Bot username** is the bot you want to talk to, `@something`. Downloaded files land in **Window > Settings... > CD rip folder** - the same folder a CD rip uses, since both are raw material for a recording rather than a music library; there is no separate Telegram folder setting any more.

> [!NOTE]
> There is no API ID or API Hash to fill in. xD-Tools carries its own, so signing in is the only step. If a build ever ships without them it says so plainly instead of failing to connect.

## Signing in

xD-Tools signs in as **your own Telegram account**, not as a bot. That is not a design preference: Telegram's Bot API forbids one bot from messaging another, so the only way to talk to your bot the way a person would is to be a person.

![Sign in to Telegram. Phone number, then the code Telegram sends you, then a password if you use two-step verification.](img/telegram-login.png)

*Sign in to Telegram. Phone number, then the code Telegram sends you, then a password if you use two-step verification.*

**Sign in to Telegram...** asks for your phone number, then the code Telegram sends to your other devices, then - if you have two-step verification on - your password. It is the same sequence the Telegram app itself uses.

> [!WARNING]
> The sign-in is saved locally, in `telegram.session` next to xD-Tools' own settings. That file is equivalent to being logged in to your account: it is not encrypted, and it is not something to copy onto another machine or send to anyone.

**Sign out**, next to Sign in, deletes that saved session, so the same Experimental Settings window is also where to leave the account you signed in with.

## The conversation

**Experimental > Download Album from Telegram Bot...** opens a plain chat. It appears only once a sign-in has been saved.

![The chat, with the download queue on the right.](img/telegram-chat.png)

*The chat, with the download queue on the right.*

Deliberately a plain chat rather than a search box: your bot's commands are yours, and xD-Tools cannot know them. So it shows whatever the bot sends and lets you drive it - text, its inline buttons, and any file it attaches. **Quick commands** sends `/start` or `/help` with one click, since almost every bot understands those.

Two conveniences worth knowing. Whatever the bot writes is **translated underneath the original**, into whichever language xD-Tools is set to - the original stays, because a translation can be wrong and an exact command or filename is better read as sent. And a bot that edits its own message to build a menu, rather than sending a new one each time, is followed correctly: the message changes in place, as it does on your phone.

A **photo the bot sends** - cover art, a screenshot, anything that is not a downloadable file attachment - can be clicked once it has finished loading, to save it to disk. Nothing about it joins the download queue below; this is for a one-off image, not an album's worth of files.

## The download queue

Files never appear in the conversation - they go to the **queue on the right**, which is the only place a file's name, size, progress and speed are shown. A whole album arriving as twenty attachments would otherwise bury the conversation under twenty near-identical rows.

Downloading starts by itself, and at most three files download at once. A failed one gets a **Retry** button rather than disappearing. A summary line above the queue keeps a running total while several files are in flight - how many are done, queued and downloading, the overall percentage, and the combined speed - so the state of a twenty-file album is one line to glance at rather than twenty rows to add up.

## From download to disc

Files from every session pile up in the one download folder, so several albums end up side by side. **Sort into Album Folders** separates them: one subfolder per album, named from the tags, with anything untagged grouped by when it arrived.

> [!NOTE]
> Sorting only ever moves audio files. A cover image the bot sent alongside the tracks, or anything else already in that folder, is left exactly where it is.

**Record Downloaded Albums...** then goes to the recording flow. It sorts first, so you cannot accidentally record two albums onto one disc, and asks which album if there is more than one. From there it is the ordinary recording window "Recording a folder of files" describes - which is also why this needs the MDRem adapter on a MiniDisc project, even though downloading does not.

**Open Download Folder** opens it in your file manager, for a look before recording.

Both operations are also on the **Recording** menu without opening the chat at all, for files downloaded earlier: **Sort Audio Folder into Albums...** and **Record from Audio Folder...** - named for the one folder they act on (the same one a CD rip fills) rather than for Telegram specifically, since a folder recorded this way need not have come from the bot at all.

> [!TIP]
> Both buttons go quiet while anything is still downloading - sorting or recording half-written files would be worse than waiting.
