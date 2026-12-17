# Fade

A menu bar to-do list for macOS. Finished tasks delete themselves after a delay
you choose.

## What it does

Click the menu bar icon, type a task, hit Return. Click the circle to check it
off. It slides into **Completed** with a countdown showing how long until it
disappears on its own.

Settings, from the gear menu:

- **Finished tasks disappear:** never / 1 hour / 6 hours / 24 hours / 3 days / 1 week
- **Show count in menu bar**
- **Animate completing tasks** -- strike, fade, then move to Completed; off moves it instantly
- **Open at login**

Hovering an unfinished task reveals a **flag** to set priority and **✕** to
delete it now. Unfinished tasks can be dragged to reorder within their
priority level.

## Priority

Three levels. High rises to the top with an orange stripe, low sits at the
bottom in dimmer text, normal shows nothing at all.

## How the auto-delete works

Each task records when it was checked off. Every 30 seconds Fade drops any
completed task past its limit and rewrites its JSON file. If the app is not
running, nothing is deleted; it catches up next launch. Un-checking a task clears its completion time, so it stops counting
down.

Tasks are plain JSON, readable and editable by hand.

## Updates

On launch Fade asks GitHub once whether a newer release exists. If one does, a
banner offers **Update** or **Later**.

## Installing

Download the DMG or ZIP from the [**Releases page**](../../releases/latest).
Open the DMG or unzip the archive, then drag **Fade.app** into your Applications folder.

### If Apple can’t verify Fade

Fade hasn’t been notarized by Apple. Only continue if you trust the download
and are confident it hasn’t been modified.

1. Open **Fade** from Applications, then dismiss the verification alert.
2. Go to **System Settings → Privacy & Security** and scroll down to **Security**.
3. Click **Open Anyway** beside Fade and confirm.

The button appears for about an hour after a blocked launch. If it’s missing,
try opening Fade again. On managed Macs, contact your administrator.

**Stop if macOS says the app is damaged or will harm your Mac.**
See [Apple’s guide to these warnings](https://support.apple.com/en-us/102445).

**Apple silicon only** (M1/M2/M3/M4). It will not run on an Intel Mac.

## Source

The source is in a private repo. This one holds the builds.

## Bugs

Open an [issue](../../issues). This has run mostly on my own Mac, so real
reports are useful.
