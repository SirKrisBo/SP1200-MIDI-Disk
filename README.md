# SP-1200 MIDI Disk

SP-1200 MIDI Disk is a disk drive for the E-mu SP-1200 drum machine that runs in your web browser. The SP-1200 saves its
sequences and sounds to the page over MIDI, with its own Disk functions, and loads them back the same way. The page keeps
one disk, as a floppy holds one, and saves it to a file on your computer or phone. It also lists what a disk holds, as
the SP-1200's own catalogs list it, and opens HxC floppy images (.hfe) and SP-12 files. Everything is in one web page;
it sends nothing anywhere.

**Open it here: <https://sirkrisbo.github.io/SP-1200-MIDI-Disk/>**

## What you need

- An SP-1200 running **Software Rev 1.3**, the SP-1200 operating system with the MIDI medium. Software Rev 1.3 is available here as an HFE
  boot-disk image. The MIDI page will only work with Rev 1. An SP-1200 with Rev 1.2 can use the SP-12 MIDI Disk page
  through its boot menu.
- Chrome or Edge on Windows, Mac, Linux or Android. Safari, and every browser on iPhone or iPad, have no Web MIDI.
- A USB MIDI interface.
- Two MIDI cables, one each way.

## Your first save, in 5 steps

1. **Cables:** the SP-1200's MIDI OUT to your interface's IN, and the interface's OUT to the SP-1200's MIDI IN.
2. **Connect:** open the page and press **CONNECT**. When the browser asks, allow MIDI devices, including *control and
   reprogram* (that is SysEx; the SP-1200 needs it).
3. **Ports:** choose **MIDI In** (the port the SP-1200's MIDI OUT goes to) and **MIDI Out**. The screen says
   **SP1200 MIDI Disk**.
4. **On the SP-1200:** press **DISK**. At **1 = Disk / 2 = MIDI** press **2**, then **2** again (Save Sounds; **1** is Save
   Sequences).
5. **Keep it:** when the screen says **Done / Sounds written**, press **SAVE** in the web MIDI tool to save the disk as a `.sp1200` file.

To send it back, LOAD the file in the web MIDI tool and use Load Sounds (Disk, 2, 5), Load Sequences (Disk, 2, 3) or Load Sequences and Sounds
(Disk, 2, 0) on the SP-1200. **HELP** on the page explains everything else.

On Windows only one program can use a MIDI port at a time, so close DAWs and other MIDI programs first. On Android, open
the page from its https address above, not from a file.

## What it can do

- Every Disk function of the SP-1200 over MIDI: Save Sequences, Save Sounds, Load Sequences, Load Segment #, Load Sounds,
  Load Sound #, Catalog Sequences, Catalog Sounds, Load Sequences and Sounds. (Format / Copy Software is for the floppy
  only.)
- **CATALOG**: the segments 00-99 and the sounds (names, memory bank, length), read as the SP-1200's catalogs read them.
- **LOAD**: `.sp1200` files, `.hfe` floppy images (HxC) and plain 573,440-byte disk images. A floppy image that carries
  the SP-1200's operating system is read too: the OS blocks are disregarded. **SP-12 files** (`.sp12` from the SP-12 MIDI
  Disk page, `.SPLB12` / `.SPLQ12`, `.SP12`, `.SQ12`) are imported into the disk: sequences into the sequences, sounds
  into the sounds (banks 0, 1, 6 and 7; sounds of other banks are left out and listed), each sound named as the SP-1200
  names a sound that has no name (D1-D8 for sounds 1-8 ... A1-A8 for sounds 25-32). The page asks before it replaces
  anything.
- **SAVE**: asks which file. **.sp1200** (the default): the disk's data only (sequences, sound names and settings, the
  four sound banks), to load here again. **HFE**: the same data as a floppy image, a data disk with no operating system,
  for an HxC floppy emulator or a Gotek with FlashFloppy or HxC firmware (a factory Gotek cannot read SP-1200 disks).
  Copy it to the USB stick or SD card under a free name of the series `DSKA0000.HFE`, `DSKA0001.HFE` ...; once the
  SP-1200 has started from its OS disk, select the image and load it from the floppy.
- **LOG**: every MIDI message, to copy or download; **UNDO** brings back a disk that was replaced while it was in no file.
- The disk stays in the browser between visits; save it to a file to be sure.

## Software Rev 1.3

Software Rev 1.3 is E-mu's Software Rev 1.2 with the MIDI medium added: **DISK** asks **1 = Disk / 2 = MIDI**, and on 2
the Disk functions 0-8 work with this page. The MIDI sample dump was removed to make room; nothing else changed. Download
it from this repository.

- DSKA0000.HFE is the boot disk as a floppy image for a Gotek with **FlashFloppy** or **HxC** firmware,
  or an HxC SD floppy emulator. A factory Gotek cannot serve the SP-1200's disk format. Copy the file to the root of the
  USB stick (or SD card) select it and switch the SP-1200 on. The screen shows **Software Rev 1.3**.

**NOTE: I do not own an SP-1200.** I own an SP-12 and have fully annotated the Z80 ASM source. The SP-1200's firmware is almost idential.
Rev 1.3 has been extensive tested in an SP-1200 emulator. Every Disk function was run there, over MIDI and on the floppy. If you try it,
please tell me how it goes.

## An SP-1200 without Software Rev 1.3

Every SP-1200 can load SP-12 files through its boot menu, from the **SP-12 MIDI Disk** page
(<https://sirkrisbo.github.io/SP12-MIDI-Disk/>), not from this one: hold **DISK** while you switch the SP-1200 on, press
**2** (MidiDisk), then **1** (Seqs) or **2** (Snds). On the SP-12 page press **SEQ** or **SOUND** for the disk it reads,
and for sounds turn **V2.6 LOCK** on: the boot menu takes only the sounds of memory banks 6 and 7. Then **3** (MakeDsk)
writes what the SP-1200 loaded to its floppy. The SP-12 page also opens this page's `.sp1200` files and `.hfe` images.

This tool will only work with Rev 1.3. The SP-1200 boot menu or an SP-12 will not work and will show **NoDisk Connected**.
The tool's screen will show **Not Rev 1.3 / Use SP-12 page**.

## Files

A `.sp1200` file holds an SP-1200 disk's data: a 16-byte header ("SP1200DK", version 1, the first block and the number of
blocks) and then the disk blocks, 3,584 bytes each, exactly as the SP-1200 writes them to a floppy. The page writes blocks
12-135 (444,432 bytes in all). An `.hfe` file from SAVE is the same blocks written into a blank formatted SP-1200 disk
(2,540,544 bytes; blocks 0-11, the OS's place, left empty).

## How it was tested

Every Disk function over MIDI was run on an emulated SP-1200 with Software Rev 1.3, against this page's drive and the 19
disks of an SP-1200 sound library. Saves from the web tool match the original disk images byte for byte.

## Credits and licence

Copyright (C) 2026 Kris O'Sullivan. Free software under the GNU General Public License, version 3 or (at your option) any
later version, with no warranty: see [LICENSE](LICENSE).

The SP-1200 and the SP-12, their operating systems and their disk formats are E-mu Systems' work; SP-1200, SP-12 and E-mu
are trademarks of their respective owners. Not affiliated with E-mu Systems.
