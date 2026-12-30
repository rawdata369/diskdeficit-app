# Disk Deficit

***Your drive, crystal clear.*** A disk space analyzer for the Mac, by [RawData Studio](https://rawdatastudio.com). Its own site: [diskdeficit.com](https://diskdeficit.com).

Disk Deficit shows you, the moment it opens, what is filling your Mac's drive, and lets you clear it safely. It is built for Macs on Apple Silicon, and for anyone who has watched a 256 GB or 512 GB drive fill up and found macOS's own Storage panel no help.

**Version 1.6 is out, and free to download** · [Get it at diskdeficit.com](https://diskdeficit.com/#get) · Apple Silicon, macOS 14 or later

Or with [Homebrew](https://brew.sh): `brew install --cask rawdata369/tap/disk-deficit`

Scanning, the treemap, search, Developer Space, where the space went, how much a drive grew, and moving things to the Trash with Put Back are free for good. Moving things to another drive, every folder that grew, Make room's list of large files not changed for long, and Delete Immediately, which skips the Trash, are Premium: each free to try for 14 days, then $6.99 once for up to 3 Macs, or $12.99 once for a household of up to three, on up to 9 Macs. No subscription.

> This repository is Disk Deficit's public home: screenshots, progress, and a place for your questions and ideas. The app's source code is private.

## The Idea
- **See it at once**: your main drive's health the moment the app opens, external drives a click away
- **The treemap crystal**: your drive drawn as an octagon of cut crystals, each one a folder or file eating its space. The bigger the crystal, the bigger the deficit
- **Go deeper with a click**: into any folder, crystal by crystal, or as a sorted list
- **Act with confidence**: Reveal in Finder, or move to the Trash after you see exactly how much space it gives back. Nothing is deleted for good without asking
- **Private by design**: what it scans stays on your Mac. No account, no analytics, no telemetry

## What's Built So Far
- **Your drives, filled as far as they are used**: every drive on the Mac shown as an octagon, filled with crystals from the bottom as far as it is used, so a full drive stands out from an empty one at a glance; with its name, capacity and free space as Finder sees them. Plug in or eject a drive and the list follows. Folders you scanned lately are one click away
- **A fast scan on every processor core**: a whole internal drive of 1.8 million files and 240,000 folders in under nine seconds, using about half a gigabyte of memory. While it scans, the drive's octagon fills with crystals and a card tells what the drive is, how it is connected, its format, and how fast it is reading and writing
- **Sizes you can trust**: the space files really take, with hard-linked files and copies that share their space counted once, in decimal units as Finder or binary units as Terminal. After a whole-drive scan, a button shows where the drive's used space went: what was found, macOS's own volumes, what could not be read, and the purgeable space macOS frees when it needs room
- **What grew**: scan a drive again a day or more later and, when it has changed by 1 GB or more, a line says by how much and which folder holds most of it. With Premium, see every folder that grew or shrank, since any scan kept
- **Make room**: when a scan finds large files you have not changed for 180 days or more, see how much they take, for free. With Premium, drag a slider to the space you need, see the folders that would cover it, tick what can go and move it to the Trash together. Nothing is ticked for you
- **Move to another drive**: pick files or folders and move them to an external drive. Every file is copied, read back from the drive and compared before the original goes to the Trash. Bring Back returns them whenever you like, and it is always free. Works with Mac-formatted drives. It is not a backup: afterwards the one copy is on that drive. Part of Premium
- **Developer Space**: find the build folders and downloads your tools can make again: Rust, Node, Swift, Xcode, Python, Gradle, CocoaPods and Homebrew. Each one says what brings it back, and if there's something else inside, like a release you built, it tells you to look first. Free for good
- **The treemap crystal**: your drive drawn as an octagon in a bevelled frame, beside the list and always on the same folder. Cut crystals fill it edge to edge, one for each folder and file, sized by the space it takes; folders take the colour of what fills them. Hover for a crystal's name, size and share, click a folder to go inside
- **Find anything**: type a name and see every match below the folder you are in, largest first, with where each one is and the space they take together; pick a kind (folders, files, videos, documents and more), or a kind alone to see the largest of that kind anywhere on the drive
- **Clear space safely**: choose one item or several, in the list or the crystal, and move them to the Trash with their total shown first; Put Back returns them with one click. All of that is free. Or, with Premium, delete immediately when you are sure, with the size first and Return cancelling. When another name or copy still holds a file's data, Disk Deficit says how much space really comes back
- **What your Mac needs is never offered**: macOS's own files and data, your home folder and its standard folders, and everything macOS protects for your privacy (your contacts, calendars, reminders, notes, messages, mail and Photos library). Disk Deficit says why
- **Stays up to date**: change something in Finder after a scan and Disk Deficit notices; a quiet note offers Refresh, which catches up without scanning everything again, with its progress and Cancel. It speaks up only when enough has changed, so macOS writing its own logs and caches does not set it off
- **Full Disk Access asked for, never assumed**: the app explains why it helps and opens the right System Settings page, or carries on with limited access and lists every place it could not read
- **Made to be yours**: light or dark, decimal or binary sizes, the recent scans it keeps; the window and the list's width stay as you left them. VoiceOver throughout: the drives, the list, every crystal and every action
- **Private by design**: nothing about your files leaves your Mac. The app uses the network only for Check for Updates, when you choose it, and to check a Premium key with Polar, who sells it: the key, an anonymous id for the Mac and its model, about every 14 days. If the app ever stops unexpectedly, it says so the next time it opens and shows you the report, which stays on your Mac

## From the Build
![A home folder as an octagon of crystals: each crystal a folder, coloured by the kind of file that fills it](media/home-folder.png)
*A home folder drawn as an octagon of crystals: each crystal a folder, coloured by the kind of file that fills it, beside the list largest first.*

<p>
  <img src="media/drives.png" width="49%" alt="Every drive on the Mac as an octagon, filled with crystals as far as the drive is used">
  <img src="media/drive-stats.png" width="49%" alt="While a drive is scanned, its octagon fills with crystals and a card tells what the drive is and how fast it reads">
</p>
<p>
  <img src="media/whole-disk-scan.png" width="49%" alt="A whole startup disk, 2.2 million files, scanned in 9.1 seconds">
  <img src="media/drive-space.png" width="49%" alt="Where the drive's used space went: found, macOS, purgeable, free">
</p>

*Your drives, filled as far as they are used; a scan with the drive's own details and speed; a whole startup disk of 2.2 million files in 9.1 seconds; and where its used space went.*

<p>
  <img src="media/search.png" width="49%" alt="Search by name and kind: every cache folder on the drive, largest first">
  <img src="media/several-at-once.png" width="49%" alt="Several items chosen at once, outlined in the list and the crystal">
</p>
<p>
  <img src="media/move-to-trash.png" width="49%" alt="One confirmation with the total before anything moves to the Trash">
  <img src="media/never-offered.png" width="49%" alt="A folder macOS protects for your privacy is never offered, and the app says why">
</p>
<p>
  <img src="media/changed-on-disk.png" width="49%" alt="A change made in Finder noticed, with Refresh to catch up">
  <img src="media/settings.png" width="49%" alt="Settings: appearance, size units, recent scans">
</p>

*Search anywhere below a folder; several things chosen at once and moved to the Trash with their total first; a private folder refused with the reason; a change made in Finder noticed; and Settings. December 2026, version 1.0.*

## Roadmap
| Phase | Status |
| --- | --- |
| Foundations | Complete · December 2025 |
| The Scanner | Complete · December 2025 |
| Seeing Your Drive | Complete · December 2025 |
| The treemap crystal | Complete · December 2026: an octagon filled edge to edge with cut crystals, each folder sized by the space it takes, holding still when something goes to the Trash; the drives drawn the same way |
| Audit and Overhaul | Complete · November 2026: scanner rebuilt (4× faster, half the memory), one native Mac app with its treemap, checked with VoiceOver, and its own icon |
| Clearing Space (Trash, Reveal in Finder) | Complete · November 2026: Reveal in Finder, Move to Trash with its size first and Put Back, several things at once, Delete Immediately, changes made in Finder noticed with one-click Refresh, and everything macOS protects for your privacy kept safe |
| Polish and Release | Under way · December 2026: drives that come and go, settings, search, where a drive's space went, drive details while scanning, and an App Store edition; a code review and cleanup before release; a signed, notarized app; version 1.0 on sale at diskdeficit.com (November 2026); a new look, the octagon of crystals, in the app and its icon (December 2026); version 1.1, free to download, with Premium to clear space in the app (December 2026); version 1.2, Move to Trash free (December 2026); version 1.3, what grew since an earlier scan (December 2026); version 1.4, Make room (December 2026); version 1.5, Developer Space (December 2026); version 1.6, Move to Another Drive (December 2026); the Mac App Store next |

## Get Involved
- **Questions, ideas, or just want to say hi?** Start a thread in [Discussions](../../discussions).
- **Feedback on something you've seen?** Open an [issue](../../issues/new/choose).
- **Follow along** at [rawdatastudio.com](https://rawdatastudio.com/diskdeficit/).
