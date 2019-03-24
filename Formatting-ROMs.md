<!--- Reference Links --------->

[installing]: https://github.com/Provenance-Emu/Provenance/wiki/Installing-Provenance
[importing-roms]: https://github.com/Provenance-Emu/Provenance/wiki/Importing-ROMs
[restoring-files]: https://github.com/Provenance-Emu/Provenance/wiki/Restoring-Files
[customizing-roms]: https://github.com/Provenance-Emu/Provenance/wiki/Customizing-ROMs
[issues-usage]: https://github.com/Provenance-Emu/Provenance/wiki/Issues-Usage
[releases-roadmap]: https://github.com/Provenance-Emu/Provenance/milestones?direction=asc&sort=title&state=open

[discord-general]: https://discord.gg/4TK7PU5
[discord-help]: https://discord.gg/NhzgrXh
[twitter]: https://twitter.com/provenanceapp

[unarchiver]: https://theunarchiver.com
[archiver]: http://www.kekaosx.com
[redump]: http://redump.org
[homebrew]: https://brew.sh
[memcardrex]: https://github.com/ShendoXT/memcardrex
[qlstephen]: https://github.com/whomwah/qlstephen/releases
[romhacking]: https://www.romhacking.net
[multipatch]: http://projects.sappharad.com/tools/multipatch.html
[floatingips]: https://github.com/Alcaro/Flips
[xdelta]: https://sourceforge.net/projects/xdelta3-gui

<!------------------------------>

To avoid any issues with [Importing ROMs][importing-roms], check to make sure your files are formatted correctly.
- ✅&nbsp; **[Supported Formats](#supported-formats)**
  - [ROMs](#roms) · *by system*
  - [ROM Archives](#rom-archives)
  - [Multi-file ROMs](#multi-file-roms)
  - [Multi-disc Games](#multi-disc-games)
- 🔀&nbsp; **[Converting Formats](#converting-formats)**
  - [Converting ROMs](#converting-roms)
  - [Editing Memory Cards](#editing-cards)
  - [UnECM](#unecm) · *restore original format from `.ecm` files*
- #️⃣&nbsp; **[Patching](#patching)** · *applying translations, hacks, etc…*
- ⏬&nbsp; **[Archiving](#archiving)**
- ⏩&nbsp; **[Batching](#batching)** · *batch renaming and (re)archiving*





----

<sup>⚠️&nbsp; Please refer to the [Known Issues](#known-issues-alt) regarding Formatting ROMs, and read [Issues Usage][issues-usage] _before_ posting a new one.</sup><br>


Supported Formats
-------------

### ROMs

| Manufacturer | System                                             |  Supported Format(s) / Extensions     |
|--------------|----------------------------------------------------|---------------------------------------|
| Atari        | 2600                                               | `.a26` <sub><sup>*(.bin)*</sup></sub>   |
|              | 5200                                               | `.a52` <sub><sup>*(.bin)*</sup></sub>   |
|              | 7800                                               | `.a78` <sub><sup>*(.bin)*</sup></sub>   |
|              | Jaguar                                             | `.j64`, `.jag` <sub><sup>*(.bin, .rom)*</sup></sub> |
|              | Lynx                                               | `.lnx`                                  |
| Bandai       | WonderSwan                                         | `.ws `                                  |
|              | WonderSwan Color                                   | `.wsc`                                  |
| NEC          | PC Engine / TurboGrafx-16                          | `.pce `                                 |
|| PC Engine Super CD-ROM² System / TurboGrafx-CD | `.cue + .bin/iso`, <br>`.ccd + .img + .sub` <br><sub><sup>*[multi-file ROM](#multi-file-roms)*</sup></sub>|
|              | PC Engine SuperGrafx                               ||
|      | PC-FX             | `.cue + .bin/iso`, <br>`.ccd + .img + .sub` <br><sub><sup>*[multi-file ROM](#multi-file-roms)*</sup></sub>|
| Nintendo     | Nintendo Entertainment System / Famicom            | `.nes`                                 |
|              | Famicom Disk System                                | `.fds`                                  |
|              | Game Boy                                           | `.gb `                                |
|              | Super Nintendo Entertainment System / Super Famicom | `.snes`, `.smc`, `.sfc`, `.fig`       |
|              | Game Boy Color                                     | `.gbc`, `.sgb`                        |
|              | Virtual Boy                                        | `.vb`                                 |
|              | Nintendo 64                                        | `.n64`, `.z64  `                          |
|              | Game Boy Advance                                   | `.gba`                                  |
|              | Pokemon mini                                       | `.min`                                  |
| Sega         | SG-1000                                            | `.sg`                                   |
|              | Master System                                      | `.sms `                                 | 
|              | Genesis / Mega Drive                       | `.md`, `.smd`, `.gen` <sub><sup>*(.bin)*</sup></sub>|
|              | Game Gear                                          | `.gg`                                   |
|              | Sega CD / Mega CD | `.cue + .bin` <sub><sup>*[multi-file ROM](#multi-file-roms)*</sup></sub>   |
|              | 32X                                                | `.32X`, `.32x`                            |
|              | Saturn                                             | `.iso`, <br>`.cue + .bin/iso`, <br>`.ccd + .img + .sub`, <br> `.mds + .mdf` <br><sub><sup>*[multi-file ROM](#multi-file-roms)*</sup></sub>|
| SNK          | Neo Geo Pocket                                     | `.ngp `                                 |
|              | Neo Geo Pocket Color                               | `.ngc`, `.ngpc`, `.npc`               |
| Sony         | Playstation       | `.cue + .bin/img/iso`, <br>`.ccd + .img + .sub` <br><sub><sup>*[multi-file ROM](#multi-file-roms)*</sup></sub>   |

- Unsupported extension (.ext)? Try renaming it to a supported one, listed above.
  <br><sub> …to batch process an entire library (ie. change `.bin` → `.md` and re-archive all), see [Batching](#batching).</sub><br>
- DO NOT rename [multi-file ROMs](#multi-file-roms) unless you alter `.cue` file contents as well.
- _All_ [multi-file ROMs](#multi-file-roms) ***must*** be contained in a single-file archives.[°](#requirements-footnote) &nbsp;([Instructions](#multi-file-roms))
- _All_ [multi-disc games](#multi-disc-games) ***must*** include a `.m3u` file in their archive. &nbsp;([Instructions](#multi-disc-games))

<sub>° Though not required, it's recommended to archive _all_ ROMs, individually.</sub><br>


### ROM Archives

| Supported Formats    | Recommended |
|----------------------|-------------|
| `.zip`, `.7z`        | `.7z`       |

<sup>⚠️&nbsp; Loose files *only*. DO NOT contain folder(s) within an archive (this is a [known issue](#known-issues-alt) and will result in crash)!</sup><br>

#

### Multi-file ROMs

A ROM consisting of multiple files: `.bin` + `.cue` for CD-based games (Sega CD, Playstation, etc…) ***must*** be contained together in a _single_ `.zip` or `.7z` archive as a ROMset _before_ importing and _both files are required_.[¹](#multi-file-roms-footnote1)<br>
<sub>🔍&nbsp;  For a quick way to preview `.cue` files on macOS, install the [qlstephen QuickLook plugin][qlstephen].</sub><br>

#### ROMsets: 

Examples of [game].7z contents:
``` 
    [game].bin
    [game].cue
```
```
    [game] (Track 1).bin
    [game] (Track 2).bin
    [game].cue
```
``` 
    [game].ccd
    [game].img
    [game].sub
```
<sub>⚠️&nbsp;  If 3x ROMsets `.ccd + .img + .sub` are not importing correctly. Move `.sub` file into its system directory, manually.</sub><br>
<sup>⚠️&nbsp; Loose files *only*. DO NOT contain folder(s) within an archive (this is a [known issue](#known-issues-alt) and will result in crash)!</sup><br>

#### .cue Files:
<a id="multi-file-roms-footnote1"></a><a id="multi-file-roms-footnote2"></a>`.cue` files are plain text and will generally look something like this (unless it specifies additional audio track details). The name of the `.bin` specified file ***must*** match verbatim the name of the actual `.bin` file.[²](#multi-file-roms-footnote2)

Contents of [game].cue:
``` 
FILE "[game].bin" BINARY
  TRACK 01 MODE2/2352
    INDEX 01 00:00:00
```

<sub>¹ If you need to restore a missing/damaged `.cue` file, you may want to check out the archives at [redump.org][redump].</sub><br>
<sup>² If you change the `.bin/cue` filenames you ***must*** change the contents of the `.cue` file, _at your own risk._</sup><br>
<sup><sup>&nbsp;&nbsp; …archive filenames, however, are irrelevant as they are discarded after unarchiving.</sup></sup><br>

#

### Multi-disc Games

All multi-disc games ***must*** include a `.m3u` file _in_ their `.zip` or `.7z` ROMset ([multi-file](#multi-file-roms)) archive. Disc numbering filenames need to be in this ***exact*** format: `…(Disc #).ext`<br>
<sub>🖋&nbsp;  If renaming and using `.bin + .cue` ROMset make sure to read the requirements for [.cue files](#multi-file-roms-footnote1) in [Multi-file ROMs](#multi-file-roms).</sub><br>
<sub>🔍&nbsp;  For a quick way to preview `.m3u` files on macOS, install the [qlstephen QuickLook plugin][qlstephen].</sub><br>

**Contents of Final Fantasy VII (USA).7z**:
``` 
    Final Fantasy VII (USA) (Disc 1).bin
    Final Fantasy VII (USA) (Disc 1).cue
    Final Fantasy VII (USA) (Disc 2).bin
    Final Fantasy VII (USA) (Disc 2).cue
    Final Fantasy VII (USA) (Disc 3).bin
    Final Fantasy VII (USA) (Disc 3).cue
    Final Fantasy VII (USA).m3u
```

<a id="multi-disc-games-footnote">`.m3u` files can be created as plain text and ***must*** _contain_ and _match exactly_ the names of _all_ and _only_ the `.cue` files for the game.[³](#multi-disc-games-footnote)

**Contents of Final Fantasy VII (USA).m3u**:
``` 
    Final Fantasy VII (USA) (Disc 1).cue
    Final Fantasy VII (USA) (Disc 2).cue
    Final Fantasy VII (USA) (Disc 3).cue
```

<sub>³ `.m3u` filenames are independent of the `.bin/cue` files, but a truncated name is recommended: ~`—(Disc #)`~ </sub><br>
<br>

----

Converting Formats
------------------

### <a id="converting-roms"></a>Converting ROMs

- **Cartridge-based ROMs** generally do not need converting. Formats like `.bin` vs `.md` or `gen` (Sega Genesis) or `.sfc` vs `.smc` (Super Nintendo) are generally just different filename extensions for the same format to simplify identifying shared formats across systems and avoid conflicts. They are basically interchangeable and you can simply rename them to a [supported extension](#supported-formats).
- **CD-based ROMs* require certain [supported formats](#supported-formats)…
  - If supported, you may just be missing an additional file like a `.cue` file for a [multi-file rom](#multi-file-roms). If so, you may want to check out the archives at [redump.org][redump] in order to restore it properly.
  - If your filetypes are not supported (`.iso`, `.mds`, `.nrg`, etc…) or have been restructured via `ecm` (ie. `.bin.ecm`) you may need to convert them with a disc image conversion app.

### <a id="editing-cards"></a>Converting & Editing Memory Cards

- PSX memory card formats can be converted to `.mcr` and edited with apps like [MemcardRex][memcardrex].

### UnECM

#### <a id="unecm-mac"></a>Mac
1. Install [Homebrew][homebrew] *(if you don't have it)* in Terminal¹ with:<br>
`/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`
2. Install via Homebrew with: `brew install ecm`
3. Use `unecm [path to .ecm file]` to restore the original format. 


<sub>¹ The Terminal app can be found in: */Applications/Utilities*</sub><br>
<sub>💢&nbsp; If you get stuck or run into any errors, check out [Troubleshooting](#troubleshooting-alt).</sub><br>


#### <a id="unecm-windows"></a>Windows
Use these [Instructions](https://www.lifewire.com/ecm-file-2620956), for now.

----

Patching
--------
A great resource for ROM hacks and translations can be found at [romhacking.net][romhacking]. Note that usually the target ROM version needed is specified with md5 checksum for the exact ROM to patch - make sure it matches your target file. To apply the patches you will need a patcher for the various formats:

- Mac: 
  - [MultiPatch][multipatch]: `.ips`, `.bps`, `.ups`, `.ppf`, `.bsdiff`, `.bdf`, `.xdelta`, `.dat`
- Windows: 
  - [Floating IPS][floatingips]: `.ips`, `.bps`
  - [XDelta][xdelta]: `.xdelta`

----

Archiving
---------

### <a id="archiving-mac"></a>Mac

#### <a id="archiving-mac-requirements"></a>Requirements:
- [Keka][archiver]

#

#### <a id="archiving-mac-setup"></a>Setup
1. Set your default app unarchiving (`.zip`, `.7z`, `.rar`, etc…) to Keka:
   1. Select a single archive per filetype and File→Get Info (`⌘I`)
   2. Change `Open with:` to Keka and hit `Change All…`.
2. Open Keka and select `.7z` and the following settings: 
   - [x] Solid archive  
   - [x] Exclude Mac resource forks
   - [x] Delete file(s) after compression

#### <a id="archiving-mac-archive"></a>Archive
1. Drag & Drop ROM file (or files if multi-file ROM, such as `.cue + .bin`) onto Keka. Done.

<sup>⚠️&nbsp; Loose files *only*. DO NOT contain folder(s) within an archive (this is a [known issue](#known-issues-alt) and will result in crash)!</sup><br>

### <a id="archiving-windows"></a>Windows
*(coming later…)*

<sup>⚠️&nbsp; Loose files *only*. DO NOT contain folder(s) within an archive (this is a [known issue](#known-issues-alt) and will result in crash)!</sup><br>

----

Batching
--------
⚠️ This only applies to single file ROMs. DO NOT batch process multi-file ROMs.

### <a id="batching-mac"></a>Mac

1. Setup and Requirements from [Archiving](#archiving).

**If Unarchiving, first…**
1. In Finder, Select all (`⌘A`) ROM archives and File→Open (`⌘O`) to unarchive all.
2. When complete, the Finder should still have all the archives selected. Delete them all (`⌘␡`).

**If Renaming files…** 
1. In Finder, Select all (`⌘A`) ROMs and Right-Click to `Rename items…`
    - *Example:* `Replace Text:` Find: `.bin` Replace with… `.md`

**If Re-archiving…**
1. In Keka, enable: 
    - [x] Archive as single files
2. In Finder, Select all (`⌘A`) ROMs and drop them all onto Keka. Done.

#

### <a id="batching-windows"></a>Windows

**If Renaming files…** 
1. Open the Command Prompt with `⊞R` and type `cmd`
2. Enter `cd ` and the [file-path] to a set of ROMs.<br>
  <sub>[file-path]: right-click the folder and select "Properties" and apply via copy/paste.</sub><br>
3. *Example:* `rename *.bin *.md`


#

<a id="troubleshooting-alt"></a>

#### <a id="known-issues-alt"></a>⚠️&nbsp; Known Issues:
- Folders within an archive will result in crash. Archive loose files *only.*