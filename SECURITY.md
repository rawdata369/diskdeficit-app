# Security

Disk Deficit reads your whole drive and can move what you choose to the Trash, so a flaw in it matters. If you find one, please tell us.

## Reporting a problem
Write to **support@diskdeficit.com** with "Security" in the subject. Please do not open a public issue or discussion for it.

It helps to include:
- the version of Disk Deficit (Disk Deficit › About) and of macOS
- what you did, what happened, and what you expected
- whether it was the direct download or the Mac App Store build

Leave out anything private: a report does not need your file names or their contents.

## What to expect
- A reply within 5 working days saying we have it
- An account of what we found and what we will do, once we have looked
- A fix in an update for anything confirmed, and your name in its notes if you would like

Disk Deficit is made by one person at RawData Studio. There is no bug bounty.

## In scope
- The app deleting, trashing or offering for deletion something it should not: macOS's own files, places macOS protects for your privacy, or anything other than what the confirmation named
- The app sending anything off your Mac beyond its two uses of the network. Check for Updates…, only when you choose it, reads a version number from diskdeficit.com and sends nothing about you, your Mac or your files. A Premium key, if you enter one, is checked with Polar, who sells it: the key, an anonymous id for the Mac, and a label with its model and the date it was activated ([what is sent](https://diskdeficit.com/privacy/))
- The licence: a key read from the Keychain by another app, or anything more than the above in what is sent to Polar
- The app reading or keeping more than it says: its log, its crash reports and its history of actions stay on your Mac
- The download itself: its signature, its notarization, or a copy served from diskdeficit.com that is not ours
- The site diskdeficit.com

## Out of scope
- What needs someone already in control of your Mac or your account
- macOS's own behaviour, such as what Full Disk Access allows any app that holds it
- Copies of Disk Deficit from anywhere but diskdeficit.com or the Mac App Store

## Supported versions
The newest release: Disk Deficit 1.4, from diskdeficit.com or, once it is approved, the App Store.
