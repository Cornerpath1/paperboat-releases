# PaperBoat downloads

PaperBoat is an unofficial, fan-made way to play Paper Mario (N64) natively on a
Meta Quest headset, an Android phone or tablet, and a PC, with online play, VR and
mixed reality views, and many extras.

**The game itself is not included.** You need your own Paper Mario (USA) ROM. The
app builds its game files from your ROM the first time you start it.

This project is not affiliated with or endorsed by Nintendo.

## Download

Get the newest files from the [Releases page](../../releases/latest).

| File | For |
| --- | --- |
| `PaperBoat-Quest-buildNNN.apk` | Meta Quest 2, 3, 3S and Pro |
| `PaperBoat-Phone-buildNNN.apk` | Android phones and tablets |
| `PaperBoat-Linux-x64-buildNNN.tar.gz` | Linux PCs (64-bit) |

## Install

**Quest**
1. Turn on developer mode for your headset.
2. Install the APK with SideQuest or `adb install`.
3. Start PaperBoat from Unknown Sources and pick your ROM when asked.

**Android phone or tablet**
1. Download the APK on the device and open it. Allow installing from this source.
2. Start PaperBoat and pick your ROM when asked.

**Linux**
1. Unpack the archive.
2. Put your ROM in the folder, named `baserom.z64`.
3. Run `./Paperboat` and choose Yes when it asks to generate the O2R file.
4. Needs (Ubuntu 24.04 names): `libsdl2-2.0-0 libglew2.2 libzip4t64 libtinyxml2-10 libspdlog1.12 libopengl0`

Keys on PC: W A S D move, X or Enter is A, C or Backspace is B, Space is Start,
P opens the PaperBoat menu, V toggles first person, M takes or releases the mouse.

## Updates

Once installed, the Quest and phone apps update themselves from the in-game menu:
Game, then Game Update.

## Online play

Online play connects on its own. Be kind to other players.

## Credits

Built on the Paper Mario PC port by Harbour Masters and the Android port by MrSco,
using libultraship and Torch. See `NOTICES.txt` for licences.
