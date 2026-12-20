# Universus Simulator

**Pick your fighter. Build your deck. Step into the arena.**

Universus Simulator is an unofficial client for playing UniVersus online, one on one, with every rule handled for you. Version 0.2 is a ground-up rebuild: a brand new engine, brand new menus and a whole lot more punch.

## Press start

1. **Grab your zip** from the downloads table below.
2. **Unzip it anywhere and launch.** Your system will try to stop the first run of an unsigned download (they all do, and none of them say why), so follow the first-run note for your platform further down.
3. **Sign in** with your [tcgs.io account](https://tcgs.io?game=universus&from=client), pick a deck and hit **Play now**. You and your rival need the same version to fight.

You bring the deck: build it on tcgs.io and it is ready to fight here. Card art streams in as you play, so the first run wants an internet connection.

## What you get

- **A brand new engine.** Every rule, every window and every card in Standard runs on a rules core rebuilt from the ground up. Checks, blocks, responses: the game handles all of it, so you can focus on outplaying your rival.
- **One button to a fight.** Play now drops you into a match with the next challenger. Rather pick your opponent? The open games list fills itself in live. Got a friend in mind? Host a private game and send them the code.
- **An arena that hits back.** Every match opens with your characters squaring off in a versus intro. Checks slam down, hits land, the crowd flashes, and Victory or Defeat slams in in paint.
- **Never lose the thread.** The window wheel names the window you are in, points at whoever has the next move and says what is being asked of you.
- **Easy on older machines.** A Low graphics setting and a capped frame rate keep modest hardware in the fight, and every menu and choice stays readable right down to 1280x720.

## Downloads

| Platform | File | Size | Built (UTC) |
| --- | --- | --- | --- |
| linux | [linux.zip](https://github.com/tkfnetwork/universus-simulator-clients/releases/latest/download/linux.zip) | 70 MB | 2026-12-20T16:15Z |
| macos-arm64 | [macos-arm64.zip](https://github.com/tkfnetwork/universus-simulator-clients/releases/latest/download/macos-arm64.zip) | 71 MB | 2026-12-20T16:17Z |
| macos-x86_64 | [macos-x86_64.zip](https://github.com/tkfnetwork/universus-simulator-clients/releases/latest/download/macos-x86_64.zip) | 75 MB | 2026-12-20T16:17Z |
| windows | [windows.zip](https://github.com/tkfnetwork/universus-simulator-clients/releases/latest/download/windows.zip) | 81 MB | 2026-12-20T16:16Z |

macOS comes as two downloads, one per processor: **macos-arm64** for Apple Silicon, which is every Mac from late 2020 onwards, and **macos-x86_64** for an Intel Mac. If you are not sure, the Apple menu, then About This Mac, names the chip.

Want to be sure you got the right file? Check your download against what was built:

```
dcff4ce4adc81037eed2d0ef526b371f3dfe180c6e9d36e1a61d2ca88613aace  linux.zip
f9e229f77982da2a9366205486c61a5e7462b8806d677f963df0ad8018ca3e38  macos-arm64.zip
1a9695e6c526cdc40b2d7771ff6c3a4ff51cf09a4ac6b7cc54749661e8dcefb5  macos-x86_64.zip
dcbcf10c215c31a400d2c4c3daec548c1a8bd7a230ee02cf679e62e77a13a2a7  windows.zip
```

## What is in each build

| Platform | Version | Engine | Access | Channel | Relay | API | Built-in deck |
| --- | --- | --- | --- | --- | --- | --- | --- |
| linux | 0.2.10 | 4.7.2.stable.mono.arch_linux.ed1daf0bf | restricted | ALPHA | hosted | default | false |
| macos-arm64 | 0.2.10 | 4.7.2.stable.mono.arch_linux.ed1daf0bf | restricted | ALPHA | hosted | default | false |
| macos-x86_64 | 0.2.10 | 4.7.2.stable.mono.arch_linux.ed1daf0bf | restricted | ALPHA | hosted | default | false |
| windows | 0.2.10 | 4.7.2.stable.mono.arch_linux.ed1daf0bf | restricted | ALPHA | hosted | default | false |

Curious what is new? What changed in each version is in [CHANGELOG.md](CHANGELOG.md). The version a build is stamped with is also written across the bottom of its home screen, in the middle, next to the commit it came from.

An `open` build lets anyone play, signed in or not. A `restricted` build is gated by login: it wants a tcgs.io account that has been granted access to this client, and signs everyone else out. A relay of `local only` means the client looks for one on the player's own machine, so that build can only pair with somebody sitting at it; `hosted` means it reaches one over the network and needs no setup.

## First run on linux

```
Universus Simulator for Linux
=============================

Unzip anywhere and run:

    ./UniversusSimulator.x86_64

If it refuses with "permission denied", the zip lost the executable bit on the
way to you. Restore it once:

    chmod +x UniversusSimulator.x86_64

Nothing needs installing: the game, its cards and the .NET runtime are all in
the one file.


What you need to play
---------------------

An account at https://tcgs.io?game=universus&from=client, and a deck of your own. Card art
is fetched as you go, so the first run wants an internet connection.
```

## First run on macos

```
Universus Simulator for macOS
=============================

There are two downloads, one per processor. macos-arm64 is for Apple Silicon,
which is every Mac from late 2020 onwards; macos-x86_64 is for an Intel Mac.
The Apple menu, then About This Mac, names the chip. The wrong one will not
start, and it fails in a way that looks like the block below rather than like
the mismatch it is.


macOS will refuse to open this the first time. That is expected, and it is not
a sign that anything is wrong with the download. It happens because the app is
signed but not notarized, and notarizing needs an Apple Developer account.

You only have to do this once.


The quick way (any macOS version)
---------------------------------

Open Terminal, type the following, then drag the app onto the Terminal window
so it fills in the path for you, and press Return:

    xattr -dr com.apple.quarantine 

It prints nothing when it works. Now open the app normally.


The clicking way (macOS 15 Sequoia and later)
---------------------------------------------

1. Double-click the app. macOS says it "cannot verify" the app. Click Done.
2. Open System Settings, then Privacy & Security.
3. Scroll to the bottom. There is a line saying the app was blocked, with an
   "Open Anyway" button. Click it.
4. Confirm with Touch ID or your password, then click "Open Anyway" again.

Older macOS (14 Sonoma and earlier) instead lets you right-click the app,
choose Open, and then Open again in the dialog. Apple removed that shortcut in
Sequoia, which is why the steps above go through System Settings.


If it just opens
----------------

Then macOS never flagged it, which happens when the file reached you without
going through a browser or a mail client. Nothing else to do.


What you need to play
---------------------

An account at https://tcgs.io?game=universus&from=client, and a deck of your own. Card art
is fetched as you go, so the first run wants an internet connection.
```

## First run on windows

```
Universus Simulator for Windows
===============================

Unzip anywhere and run UniversusSimulator.exe.

The first time, Windows will say "Windows protected your PC" and offer only a
"Don't run" button. That is expected, and it is not a sign that anything is
wrong with the download. It happens because the .exe is not signed, and signing
needs a certificate bought from a certificate authority.

Click "More info", then "Run anyway". You only have to do this once.

Nothing needs installing: the game, its cards and the .NET runtime are all in
the one file.


What you need to play
---------------------

An account at https://tcgs.io?game=universus&from=client, and a deck of your own. Card art
is fetched as you go, so the first run wants an internet connection.
```

## Copyright

These builds ship no UniVersus artwork: card images are fetched from tcgs.io as they are shown.

UniVersus, and any and all material belonging to it, is copyright UVS Games. No ownership of it is claimed here. This is an unofficial client, and is not affiliated with, endorsed by or sponsored by UVS Games.
