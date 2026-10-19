# Troubleshooting and FAQ

## I can't connect to my server
1. **Check the address.** Type it as you would in a browser, with the port for a server at home (`192.168.1.20:5000`).
2. **Android 17, server at home:** allow the *nearby devices* permission when Klover asks (Android Settings, Apps, Klover,
   Permissions). Without it the connection just hangs.
3. **Reach it from the phone.** Open the same address in the phone's browser. If that fails, the problem is the network or the
   server, not Klover.
4. **Remote servers:** make sure the address you type is the one that works from outside your home network.
5. Try *Try again* on the error screen, or sign out and sign in again.

## "Sign in again" appears
Klover renews your login by itself. If the server refuses every way of renewing (for example your password changed, or the API key
was reset), you are asked to sign in again. Your downloads and reading data stay.

## Something looks wrong after an update
Updating over an old install keeps your data. If an update refuses to install ("app not installed"), the new build was signed with
a different key: uninstall Klover, install the new APK, and sign in again.

## The first seconds feel slow
Use the **release APK from the Releases page**. A debug build of the app runs uncompiled on a phone and feels rough.

## Why does the time-left show a range?
It has not been right often enough yet. It narrows as you read. See [[Reading Stats and Time Left]].

## My progress is one page off from Kavita's web reader
Kavita stores *pages read* and its web reader resumes at that index; Klover saves and resumes by pages read. Switching between the
two in the middle of a chapter can differ by a page.

## Which Kavita versions work?
Klover is developed against Kavita's current API. If something behaves oddly on your version, open an issue and include the
version number.

## Is my data sent anywhere?
No, only to your Kavita server (and, optionally, MangaDex for chapter names; see [[Profiles and Privacy]]).

## Will the source code be published?
Yes, later. It is not part of the first release and there is no date yet.

## How do I report a bug?
[Open an issue](https://github.com/AnRomanianGuy/Klover-Kavita-Android/issues) with:
- what you did and what you expected,
- your phone model and Android version,
- your Kavita version,
- whether it happens in a downloaded chapter or an online one,
- a screenshot or screen recording if you can.

Please leave out your server address and any sign-in details.
