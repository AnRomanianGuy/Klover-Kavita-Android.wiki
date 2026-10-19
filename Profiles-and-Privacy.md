# Profiles and privacy

## Profiles
You can keep up to **twelve accounts** on the device and switch between them without typing passwords again: tap your profile
(the round picture at the top of Home, or the profile card on the left page in book posture). Each profile has its own name, ring
colour, shape and picture.

Stats, pace, history, bookmarks, streak and app settings are kept **per account**. Sign out from Settings, Account.

## What is stored, and where
- **Sign-in:** the server address, your token, refresh token and API key. The secrets are encrypted with a key in the Android
  Keystore and never leave the device.
- **Reading data** (stats, pace, history, flags, garden): small files in the app's private storage, per account. Android's backup
  may include them; the sign-in and downloads are excluded, so a restored phone has to sign in again.
- **Downloads:** files in the app's private storage.
- Klover has **no analytics, no ads and no crash-reporting service**. It talks to your Kavita server and nothing else, with one
  optional exception below.

## The one optional outside request
For a volume that is a single file with no chapter names, Klover can ask **MangaDex's public catalogue** which chapters the volume
holds. Only the **series title and volume number** are sent, never your server or login. Turn it off with *Look up chapters
online* (Settings, Reader, Controls). In incognito it only uses what was found before.

## Incognito reading
*Settings, Account, Incognito reading.* While it is on:
- no reading progress is sent to your server or kept on the device,
- nothing is counted in stats, streak or the garden,
- the "Continue" shortcut is not updated,
- the time-left estimate learns nothing, including from books you download.
A small *Incognito* label shows in the reader.

## Data saver
*Settings, Account, Data.* Covers are not loaded from the server; made-up covers stand in. Hold a cover and choose *Load this cover*
to see the real one.

## Clearing things
- *Clear cache* removes cached covers and similar (Settings, Account, Storage); downloads stay.
- *Reset all options* returns the appearance and reader options to their defaults; you stay signed in.
