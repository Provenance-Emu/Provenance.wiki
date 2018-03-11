There are multiple ways supported for importing ROMs into Provenance:
- **[Uploading](#uploading)** (via Built-in Web Server) - for iOS & tvOS
  - [Web Server UI](#web-server-ui)
  - [WebDav Clients](#webdav-clients)
- **[Downloading](#downloading)** (from Mobile Browsers) - for iOS _only_
- **[Copying](#copying)** (from Other Mobile Apps) - for iOS _only_
- **[Injecting](#injecting)** (with Desktop Apps) - for iOS and aTV4 _only_
  - ~[iTunes](#itunes)~
  - [Other Tools](#other-tools)

#### Requirements:
 - All multi-file ROMs ***must*** to be uploaded as single `.zip` or `.7z` archives.° ([Instructions](#multi-file-roms))
 - All multi-disc ROMs ***must*** include a `.m3u` file in their archive. ([Instructions](#multi-disc-games))

<sup>° Though not required, it's recommended to upload _all_ ROMs as archives.</sup>

Uploading
---------

1. Make sure your WiFi is turned on and your device is connected the _same network as your computer._
2. In Provenance: Turn on the Web Server:¹
    - Select the `+` button in the Game Library, or…
    - In Settings, select the `Import/Export` option.²

### Web Server UI
2. On computer, go to the URL `http://[deviceip]` in the pop-up dialog.
3. Open the `roms` directory and upload your ROMs.
    - _`Upload Files…` button allows multiple file selections._
    - _Drag & Drop is also supported._

### WebDav Clients

2. On computer, open a WebDav Client…
    - macOS Finder: `Menu Bar` -> `Go` -> `Connect to server...`
3. Enter `http://[deviceip]:81`, connect as guest, and Finder will mount Provenance as a new drive.
4. Open `roms` folder and Drag & Drop your files.

<sup>¹ When starting Web Server, a WebDav server is also started. On Apple TV, Provenance has an option in Settings to have the WebDav Server always running in the background to avoid having to always manually start it.</sup>

<sup>² [Exporting files](https://github.com/jasarien/Provenance/wiki/Exporting-Files) (ROMs, saves, cover art) is also supported in both methods.</sup>


Downloading
-----------

- Open a Mobile Browser (Safari, Chrome, etc)…
- Navigate to your preferred ROM host site and find your ROM and download it.
- Once downloaded, it will show the ROM file and options: `Open in...` and `Open in [appname]`
- Select `Open in...` and choose `Provenance` from the list of apps that appear. Done.


Copying
-------

- Open app where ROMs are stored or accessible…
  - _Apple Files ([iCloud Drive](https://www.apple.com/icloud/icloud-drive/)), [Dropbox](https://itunes.apple.com/us/app/dropbox/id327630330), [Google Drive](https://itunes.apple.com/us/app/google-drive/id507874739), [Nextcloud](https://itunes.apple.com/us/app/nextcloud/id1125420102), [FileBrowser](https://itunes.apple.com/us/app/filebrowser-computers-cloud/id364738545), etc…_
- Navigate to your ROMs directory and tap the ROM you wish to copy to Provenance _or_ it's button that gets you to a `Share` or `Export` option, depending on the app.
- Locate and tap `Copy to Provenance` option. Done.


Injecting
---------

### iTunes

**NOTICE:** iTunes File Sharing support is currently broken, it'll be fixed shortly. (When fixed refer to the instructions in [Other Tools](#other-tools), below until this is updated.)

### Other Tools

- Connect device to computer and open [DiskAid](https://fiplab.com/apps/disk-aid-for-mac), [iExplorer](https://macroplant.com/iexplorer), [iPhone Explorer](https://www.macblurayplayer.com/iphone-explorer-mac.htm), or similar app…¹
- Locate Provenance App.
- Navigate to `Documents/roms` (if the `roms` folder doesn't exist inside `Documents`, create it).
- Drag your ROMs into the `roms` folder. Done.

<sup>¹ [Exporting files](https://github.com/jasarien/Provenance/wiki/Exporting-Files) (ROMs, saves, cover art) is usually supported in these apps…</sup>


---------------


Multi-Files/Discs
-----------------

### Multi-File ROMs

Some ROMs consist of multiple files: `.bin` + `.cue` for CD-based games (Sega CD, Playstation, etc…). These files ***must*** be contained together in a _single_ `.zip` or `.7z` archive before importing and _both files are required_.¹ 

**Contents of [game].7z**:
``` 
    [game].bin
    [game].cue
```

`.cue` files are plain text and will generally look something like this (unless it specifies additional audio track details). The name of the `.bin` specified file ***must*** match verbatim the name of the actual `.bin` file.¹

**Contents of [game].cue**:
``` 
FILE "[game].bin" BINARY
  TRACK 01 MODE2/2352
    INDEX 01 00:00:00
```


<sup>¹ If you have lost or damaged a `.cue` file or otherwise need to locate the original track settings outlined in it you may want to check out [redump.org](http://redump.org/discs/) which archives and hosts `.cue` sheets for many if not all cd-based games.</sup>

<sup>² If you change the `.bin/cue` filenames you ***must*** change the contents of the `.cue` file, but do so at your own risk. The archive filename is irrelevant as it is discarded after unarchiving.</sup>


### Multi-Disc Games

All multi-disc ROMs ***must*** include a `.m3u` file _in_ their archive `.zip` or `.7z` archive.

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

`.m3u` files can be created as plain text and ***must*** _contain_ and _match_ the verbatim names of _all_ and _only_ the `.cue` files for the game.³

**Contents of Final Fantasy VII (USA).m3u**:
``` 
    Final Fantasy VII (USA) (Disc 1).cue
    Final Fantasy VII (USA) (Disc 2).cue
    Final Fantasy VII (USA) (Disc 3).cue
```

<sup>³ `.m3u` filename is independent of the `.bin/cue` files, but it is recommended to use the truncated name: excluding " (Disc #)"</sup>