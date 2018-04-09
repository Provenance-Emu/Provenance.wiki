<!--- Reference Links --------->

[wiki]: https://github.com/jasarien/Provenance/wiki
[installing]: https://github.com/jasarien/Provenance/wiki/Installing-Provenance
[importing-roms]: https://github.com/jasarien/Provenance/wiki/Importing-ROMs
[exporting-files]: https://github.com/jasarien/Provenance/wiki/Exporting-Files
[customizing-roms]: https://github.com/jasarien/Provenance/wiki/Customizing-ROMs
[issues-usage]: https://github.com/jasarien/Provenance/wiki/Issues-Usage
[releases-roadmap]: https://github.com/jasarien/Provenance/milestones?direction=asc&sort=title&state=open

[icloud-drive]: https://www.apple.com/icloud/icloud-drive
[dropbox]: https://itunes.apple.com/us/app/dropbox/id327630330
[google-drive]: https://itunes.apple.com/us/app/google-drive/id507874739
[nextcloud]: https://itunes.apple.com/us/app/nextcloud/id1125420102
[filebrowser]: https://itunes.apple.com/us/app/filebrowser-computers-cloud/id364738545

[diskaid]: https://fiplab.com/apps/disk-aid-for-mac
[iexplorer]: https://macroplant.com/iexplorer
[iphone-explorer]: https://www.macblurayplayer.com/iphone-explorer-mac.htm

[redump]: http://redump.org/discs/

<!------------------------------>


Provenance supports multiple ways to import ROMs, including _single-drop_ [mass-uploading](#mass-uploading):
- ⬆️&nbsp; **<a id="contents-footnote"></a>[Uploading](#uploading)** (via built-in Web Server)[¹](#contents-footnote) · for iOS & tvOS
  - [Web Server UI](#web-server-ui)
  - [WebDav Clients](#webdav-clients)
- ⬇️&nbsp; **[Downloading](#downloading)** (from Mobile Browsers) · for iOS _only_
- ➡️&nbsp; **[Copying](#copying)** · for iOS _only_
  - [Mobile Apps](#copying)
  - [AirDrop](#airdrop) · macOS → iOS or iOS → iOS
- ⤵️&nbsp; **[Injecting](#injecting)** (with Desktop Apps) · for iOS and ATV4 _only_
  - ~[iTunes](#itunes)~
  - [Other Tools](#other-tools)

<sub>¹ [Mass Uploading](#mass-uploading) ROM libraries or uploading multiple ROMs simultaneously is supported via [Uploading](#uploading) _only_.</sub><br>

#### <a id="requirements-footnote"></a>Requirements:
 - _All_ [multi-file ROMs](#multi-file-roms) ***must*** to be uploaded as single `.zip` or `.7z` archives.[²](#requirements-footnote) &nbsp;([Instructions](#multi-file-roms))
 - _All_ [multi-disc games](#multi-disc-games) ***must*** include a `.m3u` file in their archive. &nbsp;([Instructions](#multi-disc-games))

<sub>² Though not required, it's recommended to upload _all_ ROMs as archives.</sub><br>

------

<sup>⚠️&nbsp; Please refer to the [Known Issues](#known-issues-alt) regarding Importing ROMs, and read [Issues Usage][issues-usage] _before_ posting a new one.</sup><br>


<br>Uploading
-------------

1. Make sure your device's WiFi is turned on and connected to the _same network as your computer._
2. In Provenance: Turn on the Web Server:
    - Select the `+` button in the Game Library, or…
    - In Settings, select the `Import/Export` option.[¹](#exporting-footnote)
3. Web Server Active. Make not of the `[device-ip]` 
    - Web UI: `http://[device-ip]`
    - WebDav: `http://[device-ip]:81`

<sup>&nbsp;&nbsp; This is essentially the same for [Uploading Custom Cover Art][customizing-roms], with the difference of the `roms` directory.</sup><br>
<sup><sup>&nbsp;&nbsp; …to be combined with `Cover Art` as a universal `Imports` directory following the [Directory Restructure](https://github.com/jasarien/Provenance/issues/687) in [v2.0](https://github.com/jasarien/Provenance/milestone/2)</sup></sup><br>

![web-ui-imports]
### <a id="exporting-footnote"></a>Web Server UI
4. On computer, go to the URL `http://[device-ip]` in the pop-up dialog.
5. Open the directory corresponding to your build…
    - `roms` <sub>v1.4, previous</sub>
    - `Imports` <sub>1.5+</sub>
6. Upload your ROMs…
    - `Upload Files…` _button allows multiple file selections._
    - _Drag & Drop is also supported._

### WebDav Clients
4. On computer, open a WebDav Client…
    - macOS Finder: `Menu Bar` → `Go` → `Connect to Server...`
5. Enter `http://[deviceip]:81` → `Connect as Guest` → Provenance mounts as a new drive.
6. Drag & Drop or Copy/Paste your ROMs into:
    - `roms` <sub>v1.4, previous</sub>
    - `Imports` <sub>1.5+</sub>
7. _(Optional)_ tvOS: Enable Background Web Server option in Settings, if preferred.

<sup>¹ [Exporting][exporting-files] files (ROMs, BIOS, Saves, Cover Art) is also supported in both of the above methods.</sup><br>

#### <a id="mass-uploading-requirements-footnote"></a>Mass Uploading

1. On Computer, store all your Favorite ROms in _one folder._[²](#mass-uploading-requirements-footnote)
2. Update all ROMs with Custom Art all in one single drop into…
    - `Cover Art` <sub>v1.4, previous</sub>
    - `Imports` <sub>1.5+</sub>

<sub>² Requires all the [requirements](#requirements) be met _before_ [uploading](#uploading).</sub><br>


<br>Downloading
-----------

1. Open a Mobile Browser (Safari, Chrome, etc)…
2. Navigate to your preferred ROM host site, find your ROM and download it.
3. Once downloaded, it will show the ROM file and tap either… 
    - `Open in "Provenance"` → Done. or…
    - `More…` and tap `Copy to Provenance` → Done.


<br>Copying
-------

### Mobile Apps
1. Open app where ROMs are stored or accessible…
    - _Apple Files ([iCloud Drive][icloud-drive], [Dropbox][dropbox], [Google Drive][google-drive], [Nextcloud][nextcloud], [FileBrowser][filebrowser], etc…)_
2. Navigate to your ROMs directory and tap the ROM you wish to copy to Provenance _or_ it's button that gets you to a `Share` or `Export` option, depending on the app.
3. Locate and tap `Copy to Provenance` option. Done.

### AirDrop
1. Open AirDrop window via macOS Finder.
2. Drag & Drop files onto yourself/your device.
3. Locate and tap `Copy to Provenance` option. Done.

<sub>👤&nbsp; If you don't see yourself in AirDrop, try setting to `Contacts Only` or `Everyone` on both devices.</sub><br>

<br>Injecting
---------

### ~iTunes~

<sub>⚠️&nbsp; iTunes File Sharing support is currently broken… (Once resolved, refer to [Other Tools](#other-tools), until this is updated.)</sub><br>

### <a id="other-tools-footnote"></a>Other Tools

1. Connect device to computer and open [DiskAid][diskaid], [iExplorer][iexplorer], [iPhone Explorer][iphone-explorer], or similar app…[¹](#other-tools-footnote)
2. Locate Provenance App.
3. Navigate to… 
    - `Documents/roms` <sub>v1.4, previous</sub>
    - `Documents/Imports` <sub>1.5+</sub><br>
<sub>(if the folder doesn't exist inside `Documents`, create it)</sub><br>
4. Drag your ROMs into the `roms` folder. Done.

<sub>¹ [Exporting][exporting-files] files (ROMs, saves, cover art) is usually supported in these apps…</sub>

&nbsp;
----

### Multi-file ROMs

ROMs consisting of multiple files: `.bin` + `.cue` for CD-based games (Sega CD, Playstation, etc…) ***must*** be contained together in a _single_ `.zip` or `.7z` archive as a ROMset _before_ importing and _both files are required_.[¹](#multi-file-roms-footnote1) 

**Contents of [game].7z (ROMset)**:
``` 
    [game].bin
    [game].cue
```

<a id="multi-file-roms-footnote1"></a><a id="multi-file-roms-footnote2"></a>`.cue` files are plain text and will generally look something like this (unless it specifies additional audio track details). The name of the `.bin` specified file ***must*** match verbatim the name of the actual `.bin` file.[²](#multi-file-roms-footnote2)

**Contents of [game].cue**:
``` 
FILE "[game].bin" BINARY
  TRACK 01 MODE2/2352
    INDEX 01 00:00:00
```

<sub>¹ If you need to restore a missing/damaged `.cue` file, you may want to check out the archives at [redump.org][redump].</sub><br>
<sup>² If you change the `.bin/cue` filenames you ***must*** change the contents of the `.cue` file, _at your own risk._</sup><br>
<sup><sup>&nbsp;&nbsp; …archive filenames, however, are irrelevant as they are discarded after unarchiving.</sup></sup><br>


### Multi-disc Games

All multi-disc games ***must*** include a `.m3u` file _in_ their `.zip` or `.7z` ROMset ([multi-file](#multi-file-roms)) archive.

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
<br><br>

----


#### <a id="known-issues-alt"></a>⚠️&nbsp; Known Issues:
- Sometimes _loose_ `.bin` for CD-based game files are picked up as Sega Genesis/MegaDrive ROMs. Please refer to [Multi-file ROMs](#multi-file-roms) and [Multi-disc Games](#multi-disc-game).
- Failed checksum ROMs (translations, hacks, etc…) will not be matched automatically.
- Exhaustive meta data web-scraping fallbacks to additional sources for meta data are _not_ currently implemented.
- Uploading ROMs + [Custom Cover Art][customizing-roms] in _one archive_ may not yield a replacement until next Provenance quit/launch is cycled.



<!--- Ref Images --------------->
[web-ui-imports]: https://user-images.githubusercontent.com/3118097/37578507-9108d1b6-2af6-11e8-87b2-ab2384dafc6b.png