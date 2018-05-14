<!--- Reference Links --------->

[installing]: https://github.com/Provenance-Emu/Provenance/wiki/Installing-Provenance
[importing-roms]: https://github.com/Provenance-Emu/Provenance/wiki/Importing-ROMs
[restoring-files]: https://github.com/Provenance-Emu/Provenance/wiki/Restoring-Files
[customizing-roms]: https://github.com/Provenance-Emu/Provenance/wiki/Customizing-ROMs
[issues-usage]: https://github.com/Provenance-Emu/Provenance/wiki/Issues-Usage
[releases-roadmap]: https://github.com/Provenance-Emu/Provenance/milestones?direction=asc&sort=title&state=open
[v1-5]: https://github.com/jasarien/Provenance-Emu/releases/tag/1.5


[discord-general]: https://discord.gg/4TK7PU5
[discord-help]: https://discord.gg/NhzgrXh
[twitter]: https://twitter.com/provenanceapp

[unarchiver]: https://theunarchiver.com
[archiver]: http://www.kekaosx.com

<!------------------------------>


ROMs in Provenance can be modified with the following customizations: 
`Cover Art, Title, Descriptions, Genre, Publisher, Release Date, Region, Play History` — all fully editable from the Game Info View ([v1.5][v1-5]) or with the following methods:

- **[Replacing Cover Art](##replacing-cover-art)**
- **[Renaming Games](#renaming)**
- **[Editing Game Info](#editing-game-info)** · _[v1.5][v1-5], iOS only_ 

----

<sub>⚠️&nbsp; Please refer to the [Known Issues](#known-issues-alt) regarding customizing ROMs _before_ posting a new one.</sub><br>
<br>

# Replacing Cover Art

There are a couple methods of getting custom or replacement artwork into the app for iOS, and one for tvOS users, with a couple options, including single-drop [mass-replacement](#mass-replacing):


- **[Pasting](#pasting)** (from Mobile Browsers) · for iOS _only_
- **<a id="mass-replacing-footnote"></a>[Uploading](#uploading)** (via built-in Web Server)[°](#mass-replacing-footnote) · for iOS & tvOS
  - [Web Server UI](#web-server-ui) 
  - [WebDav Clients](#webdav-clients)


<sub>° [Mass Replacing](#mass-replacing) to restore Custom Art libraries or update multiple ROMs simultaneously is supported via [Uploading](#uploading) _only_.</sub><br>


#### <a id="images-left-behind"></a>Requirements:  
 - When [uploading](#uploading), _all_ of your image filenames ***must*** match[°](#images-left-behind) your ROM filenames. ([Formatting](#formatting))
 - _All_ image uploads ***must*** be either `.png` or `.jpg` formats

<sub>° If images _do not_ have a matching ROM they will stay in the directory until it has a match or deleted manually.</sub><br>

<br>Pasting
-------

1. In iOS, locate an image 
    - _Mobile Browser, Apple Photos, Files (iCloud Drive, Other Clouds, Remote Files apps, etc…_
    - Tap and hold or use whatever button gets you to… `Copy to Clipboard`
2. In Provenance (iOS _only_), lightly tap and hold for long press on the ROM you want to apply the replacement.
3. Select `Paste Custom Artwork`. Done.


<br>Uploading
---------

1. Make sure your device's WiFi is turned on and connected to the _same network as your computer._
2. In Provenance: Turn on the Web Server:
    - Select the `+` button in the Game Library, or…
    - In Settings, select the `Import/Export` option.[¹](#exporting-footnote)

<sup>&nbsp;&nbsp; This is similar to [Importing ROMs][importing-roms].</sup><br>


### <a id="exporting-footnote"></a>Web Server UI
3. On computer, go to the URL `http://[deviceip]` in the pop-up dialog.
4. Open the directory corresponding to your build…
    - `Cover Art` <sub>v1.4, previous</sub>
    - `Imports` <sub>1.5+</sub>
5. Upload your images…
    - _`Upload Files…` button allows multiple file selections._
    - _Drag & Drop is also supported._

### WebDav Clients
3. On computer, open a WebDav Client…
    - macOS Finder: `Menu Bar` → `Go` → `Connect to Server...`
4. Enter `http://[deviceip]:81` → `Connect as Guest` → Provenance mounts as a new drive.
5. Drag & Drop or Copy/Paste your images into:
    - `Cover Art` <sub>v1.4, previous</sub>
    - `Imports` <sub>1.5+</sub>
6. _(Optional)_ tvOS: Enable Background Web Server option in Settings, if preferred.

<sup>¹ [Exporting](https://github.com/jasarien/Provenance/wiki/Exporting-Files) files (ROMs, BIOS, Saves, Cover Art) is also supported in both of the above methods.</sup><br>

#### <a id="mass-replacing-formatting-footnote"></a>Mass-Replacing

1. On Computer, store all your Custom Art files in _one folder._[²](#mass-replacing-formatting-footnote)
2. Update all ROMs with Custom Art all in one single drop into…
    - `Cover Art` <sub>v1.4, previous</sub>
    - `Imports` <sub>1.5+</sub>

<sub>² Requires all the correct [formatting](#formatting) requirements be met _before_ [uploading](#uploading).</sub><br>

&nbsp;
----

### <a id="images-left-behind2"></a>Formatting
 - When [uploading](#uploading), _all_ of your image filenames ***must*** match[°](#images-left-behind2) your ROM filenames.
 - _All_ image uploads ***must*** be either `.png` or `.jpg` formats

**ROM(s):**
```
[game].[romext]
```

**Image(s):**


```
[game].[romext].[imgext]
```
<sup>&nbsp; ↑ v1.4, previous</sup><br>
```
[game].[romext].[imgext] [⚠️ Legacy format is currently broken - will cause crashes and lock out]
or…
[game].[imgext]
```
<sup>&nbsp; ↑ v1.5+</sup><br>
<sub>° If images _do not_ have a matching ROM they will stay in the directory until it has a match or deleted manually.</sub><br>
<br>

# Renaming

1. In Provenance…
    - iOS: Tap & Hold for Long Press on the ROM you want to apply rename…
    - tvOS: Select ROM and Click/Press & Hold Remote or Controller Action Button…
2. Select `Rename` 
3. Type new name. `Done`

<sub>…or alternatively you can [edit](#editing-game-info) the game title the Game Info View _(iOS only)_</sub><br>
<br>

# Editing Game Info

1. In Provenance… on the ROM you wish to edit: 
    - Tap & Hold (Long Press), or… 
    - 3D Touch and Swipe Up to bring up Game Info¹
2. Tap & Hold (Long Press) on a field.
3. Type, Paste, or Reset.² `Done`

<sub>¹ Game Info requires [v1.5][v1-5]+, Editing is supported in iOS _only_</sub><br>
<sup>² Play History (Play Count, Time Spent Playing) can be reset, but not edited.</sup><br>
<br>

----

#### <a id="known-issues-alt"></a>⚠️&nbsp; Known Issues:
- Custom Cover Art [is not retained](https://github.com/jasarien/Provenance/issues/730) on Refresh Library option in Settings, _use at own risk._ (you can always Mass Upload all of your custom artwork in one drop if you are using the [Upload](#uploading) method (instead of [Pasting](#pasting)), which is recommended, especially for large Custom Art libraries.
- Uploading ROMs + Custom Cover Art in one _archive_ may not yield a replacement until next Provenance quit/launch is cycled.
- Uploading Cover Art _before_ ROMs may not yield a replacement until next Provenance quit/launch is cycled.
- Custom Game Names are [not currently considered](https://github.com/jasarien/Provenance/issues/514) when doing Refresh Library.
- Exhaustive meta data web-scraping fallbacks to additional sources are _not_ currently implemented.
- Option to match ROMs manually or Search for Covers from within app is _not_ currently supported.
- Files with extra `.` in filename will cause a crash.