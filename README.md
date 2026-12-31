# Universus Simulator

**Pick your fighter. Build your deck. Step into the arena.**

Universus Simulator is an unofficial client for playing UniVersus online, one on one, with every rule handled for you. Version 0.2 is a ground-up rebuild: a brand new engine, brand new menus and a whole lot more punch.

## Press start

1. **Grab your zip** from the downloads table below.
2. **Unzip it anywhere and launch.** Your system will try to stop the first run of an unsigned download (they all do, and none of them say why), so follow the first-run note for your platform further down.
3. **Pick a deck** and hit **Play now**. If the home screen asks you to sign in first, use your [tcgs.io account](https://tcgs.io?game=universus&from=client). You and your rival need the same version to fight.

You bring the deck: build it on tcgs.io or import one you already have. Card art streams in as you play, so the first run wants an internet connection.

## What you get

- **A brand new engine.** Every rule, every window and every card in Standard runs on a rules core rebuilt from the ground up. Checks, blocks, responses: the game handles all of it, so you can focus on outplaying your rival.
- **One button to a fight.** Play now drops you into a match with the next challenger. Rather pick your opponent? The open games list fills itself in live. Got a friend in mind? Host a private game and send them the code.
- **An arena that hits back.** Every match opens with your characters squaring off in a versus intro. Checks slam down, hits land, the crowd flashes, and Victory or Defeat slams in in paint.
- **Never lose the thread.** The window wheel names the window you are in, points at whoever has the next move and says what is being asked of you.
- **Always the newest version.** When a new one is out, the game fetches it from the menu and restarts by itself.
- **Easy on older machines.** A Low graphics setting and a capped frame rate keep modest hardware in the fight, and every menu and choice stays readable right down to 1280x720.

## Downloads

| Platform | File | Size | Built (UTC) |
| --- | --- | --- | --- |
| linux | [linux.zip](https://github.com/tkfnetwork/universus-simulator-clients/releases/latest/download/linux.zip) | 72 MB | 2026-12-31T21:36Z |
| macos-arm64 | [macos-arm64.zip](https://github.com/tkfnetwork/universus-simulator-clients/releases/latest/download/macos-arm64.zip) | 69 MB | 2026-12-31T21:37Z |
| macos-x86_64 | [macos-x86_64.zip](https://github.com/tkfnetwork/universus-simulator-clients/releases/latest/download/macos-x86_64.zip) | 74 MB | 2026-12-31T21:37Z |
| windows | [windows.zip](https://github.com/tkfnetwork/universus-simulator-clients/releases/latest/download/windows.zip) | 79 MB | 2026-12-31T21:36Z |

macOS comes as two downloads, one per processor: **macos-arm64** for Apple Silicon, which is every Mac from late 2020 onwards, and **macos-x86_64** for an Intel Mac. If you are not sure, the Apple menu, then About This Mac, names the chip.

Want to be sure you got the right file? Check your download against what was built:

```
3cbf4b83e078ef05d73ce1bf65d68cc5941f7e0817c262c91ab60122d1273d4b  linux.zip
ba4dfa876b242d21eb69103f2cf42cf338b7695c5b22f8588b6bb3038c4eda04  macos-arm64.zip
1b40ed1eeb9349e6a6240dff01c2c5991111353f437db7a44e8bd04e5dc7b3db  macos-x86_64.zip
ac7741bb46025eb0d9149f73a0f61d92974b3e704ec58bbd627f866e2858d48f  windows.zip
```

## What is in each build

| Platform | Version | Engine | Channel | Relay | API | Built-in deck |
| --- | --- | --- | --- | --- | --- | --- |
| linux | 0.2.37 | 4.8.stable.mono.arch_linux.6b1d9928d | ALPHA | hosted | default | false |
| macos-arm64 | 0.2.37 | 4.8.stable.mono.arch_linux.6b1d9928d | ALPHA | hosted | default | false |
| macos-x86_64 | 0.2.37 | 4.8.stable.mono.arch_linux.6b1d9928d | ALPHA | hosted | default | false |
| windows | 0.2.37 | 4.8.stable.mono.arch_linux.6b1d9928d | ALPHA | hosted | default | false |

Curious what is new? What changed in each version is in [CHANGELOG.md](CHANGELOG.md). The version a build is stamped with is also written across the bottom of its home screen, in the middle, next to the commit it came from.

A relay of `local only` means the client looks for one on the player's own machine, so that build can only pair with somebody sitting at it; `hosted` means it reaches one over the network and needs no setup.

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

A deck of your own. If the game asks you to sign in, use your account from
https://tcgs.io?game=universus&from=client. Card art is fetched as you
go, so the first run wants an internet connection.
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


Move the app to your Applications folder before you open it the first time.
macOS runs an app out of a hidden copy as long as it sits where it was
unpacked, and from there the game cannot update itself.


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

A deck of your own. If the game asks you to sign in, use your account from
https://tcgs.io?game=universus&from=client. Card art is fetched as you
go, so the first run wants an internet connection.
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

A deck of your own. If the game asks you to sign in, use your account from
https://tcgs.io?game=universus&from=client. Card art is fetched as you
go, so the first run wants an internet connection.
```

## Copyright

UniVersus and all related material are © Boss Stage, Inc. No ownership is claimed here.

Universus Simulator is an unofficial fan-made client. It is not affiliated with, endorsed by or sponsored by Boss Stage, Inc.

Card images are fetched from tcgs.io. No UniVersus artwork ships with the game.
