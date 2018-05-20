<!--- Reference Links --------->

[wiki]: https://github.com/Provenance-Emu/Provenance/wiki
[installing]: https://github.com/Provenance-EmuProvenance/wiki/Installing-Provenance
[bios-requirements]: https://github.com/Provenance-Emu/Provenance/wiki/BIOS-Requirements
[importing-roms]: https://github.com/Provenance-Emu/Provenance/wiki/Importing-ROMs
[restoring-files]: https://github.com/Provenance-Emu/Provenance/wiki/Restoring-Files
[formatting-roms]: https://github.com/Provenance-Emu/Provenance/wiki/Formatting-ROMs
[multi-file-roms]: https://github.com/Provenance-Emu/Provenance/wiki/Formatting-ROMs#multi-disc-games
[multi-disc-games]: https://github.com/Provenance-Emu/Provenance/wiki/Formatting-ROMs#multi-disc-games
[customizing-roms]: https://github.com/Provenance-Emu/Provenance/wiki/Customizing-ROMs
[archiving]: https://github.com/Provenance-Emu/Provenance/wiki/Formatting-ROMs#archiving

[issues-usage]: https://github.com/Provenance-Emu/Provenance/wiki/Issues-Usage
[releases-roadmap]: https://github.com/Provenance-Emu/Provenance/milestones?direction=asc&sort=title&state=open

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


Provenance supports multiple ways to import ROMs, including _single-drop_ mass-uploading:[¹](#contents-footnote)
- ⬆️&nbsp; **<a id="contents-footnote"></a>[Uploading](#uploading)** (via built-in Web Server)<sup><sub>⏬</sub></sup> · for iOS & tvOS
  - [Web Server UI](#web-server-ui)
  - [WebDav Clients](#webdav-clients)
- ⬇️&nbsp; **[Downloading](#downloading)** (from Mobile Browsers) · for iOS _only_
- ➡️&nbsp; **[Copying](#copying)** · for iOS _only_
  - [Mobile Apps](#copying)
  - [AirDrop](#airdrop) <sup><sub>⏬</sub></sup> · macOS → iOS *or* iOS → iOS
- ⤵️&nbsp; **[Injecting](#injecting)</sub>** (with Desktop Apps) · for iOS and ATV4 _only_
  - ~iTunes~
  - [Other Tools](#other-tools)

<sup>⏬&nbsp; Mass-uploading ROM libraries or uploading multiple ROMs simultaneously is supported.</sup><br>
<sup>⚠️&nbsp; Avoid mass-uploading multi-disc ROMs.</sup><br>

#### <a id="requirements-footnote"></a>Requirements:
- 🛑 _All_ ROMs ***must*** be [formatted correctly][formatting-roms] before importing. ([Formatting ROMs][formatting-roms])
- ☑️ Certain systems ***require*** [BIOS][bios-requirements] files in order to play ROMs. ([BIOS Requirements][bios-requirements])

------

<sup>💢&nbsp; If you run into any problems, check out [Troubleshooting](#troubleshooting-alt).</sup><br>
<sup>⚠️&nbsp; Please refer to the [Known Issues](#known-issues-alt) regarding Importing ROMs, and read [Issues Usage][issues-usage] _before_ posting a new one.</sup><br>


<br>Uploading
-------------

1. Make sure your device's WiFi is turned on and connected to the _same network as your computer._
2. In Provenance: Turn on the Web Server:
    - Select the `+` button in the Game Library, or…
    - In Settings, select the `Import/Export` option.[¹](#importing-footnote)
3. Web Server Active. Make not of the `[device-ip]` 
    - Web UI: `http://[device-ip]`
    - WebDav: `http://[device-ip]:81`

<sup>&nbsp;&nbsp; This is similar to [Uploading Custom Cover Art][customizing-roms].</sup><br>

![web-ui-imports]
### <a id="importing-footnote"></a>Web Server UI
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

<sup>¹ [Restoring][restoring-files] files (ROMs, BIOS, Saves, Cover Art) is also supported in both of the above methods.</sup><br>

#### <a id="mass-uploading-requirements-footnote-uploading"></a>Mass Uploading

1. On Computer, store all your favorite ROMs in _one folder._[²](#mass-uploading-requirements-footnote-uploading)
2. Import all ROMs or Custom Art all in one single drop into…
    - `roms` and `Cover Art` <sub>v1.4, previous</sub>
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
2. Drag & Drop files¹ onto yourself/your device.
3. Locate and tap `Copy to Provenance` option. Done.

<sub>👤&nbsp; If you don't see yourself in AirDrop, try setting to `Contacts Only` or `Everyone` on both devices.</sub><br>
<sub>⏬ Mass-uploading is supported, just drag & drop multiple files. Requires all the [requirements](#requirements) be met _before_ [uploading](#uploading).</sub><br>


<br>Injecting
---------

### ~iTunes~

<sub>⚠️&nbsp; iTunes File Sharing support is currently broken… (Until resolved, refer to [Other Tools](#other-tools)</sub><br>

### <a id="other-tools-footnote"></a>Other Tools

1. Connect device to computer and open [DiskAid][diskaid], [iExplorer][iexplorer], [iPhone Explorer][iphone-explorer], or similar app…[¹](#other-tools-footnote)
2. Locate Provenance App.
3. Navigate to… 
    - `Documents/roms` <sub>v1.4, previous</sub>
    - `Documents/Imports` <sub>1.5+</sub><br>
<sub>(if the folder doesn't exist inside `Documents`, create it)</sub><br>
4. Drag your ROMs into the `roms` (v1.4) or `Imports` (v1.5) folder. Done.

<sub>¹ [Restoring][restoring-files] files (ROMs, saves, cover art) is usually supported in these apps…</sub>
<br><br>

----


#### <a id="troubleshooting-alt"></a>💢&nbsp; Troubleshooting:
- Multiple ROMs from one archive? You may be using a Region Pack ROMset, meaning more than one version of the same ROM is in your archive. Unarchive the set, isolate single region ROM file(s), [[re-archive][archiving], and…] re-import the single region ROM, individually.

#### <a id="known-issues-alt"></a>⚠️&nbsp; Known Issues:
- Sometimes _loose_ `.bin` for CD-based game files are picked up as Sega Genesis/MegaDrive ROMs. Please refer to [Multi-file ROMs][multi-file-roms] and [Multi-disc Games][multi-disc-games] (v1.4).
- CD-based, or multi-file ROMs and especially multi-disc games need to be uploaded and processed *one at a time*, until the Game Importer can be built to handle these in a queue. If yours are broken, it's best to delete the game(s) from the app UI, and delete any file remnants in the file system in ROMs (com.provenance.[system]) and from Imports using the WebUI, WebDav or an iOS file manager, and re-upload.
- Failed checksum ROMs (translations, hacks, etc…) will not be matched automatically.
- Exhaustive meta data web-scraping fallbacks to additional sources for meta data are _not_ currently implemented.
- Uploading ROMs + [Custom Cover Art][customizing-roms] in _one archive_ may not yield a replacement until the next time Provenance is quit (with App Switcher) and relaunched.



<!--- Ref Images --------------->
[web-ui-imports]: https://user-images.githubusercontent.com/3118097/37578507-9108d1b6-2af6-11e8-87b2-ab2384dafc6b.png