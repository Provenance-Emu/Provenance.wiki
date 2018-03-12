ROMs in Provenance can be modified with the following customizations:

- **[Custom Cover Art](#custom-cover-art)**
- **[Custom Titles](#custom-titles)**
- ~Custom Descriptions~ _(coming soon…)_

# Custom Cover Art

There are a couple methods of getting custom or replacement artwork into the app for iOS, and one for tvOS users, with a couple options, including single-drop [mass-replacement](#mass-replacing):


- **[Pasting](#pasting)** (from Mobile Browsers) - for iOS _only_
- **[Uploading°](#uploading)** (via Built-in Web Server) - for iOS & tvOS
  - [Web Server UI](#web-server-ui)
  - [WebDav Clients](#webdav-clients)


<sub>° Mass-Replacing to restore Custom Art libraries or multiples all at once is supported via [Uploading](#uploading) _only_. ([Instructions](#mass-replacing))</sub>


#### Requirements:
 - When [uploading](#uploading), _all_ of your image filenames ***must*** match your ROM filenames. ([Formatting](#formatting))*
 - _All_ image uploads ***must*** be either `.png` or `.jpg` formats

<sub>* If your images do not have a matching ROM they will stay in the directory until it has a match or you delete them manually.</sub>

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
2. In Provenance: Turn on the Web Server:¹
    - Select the `+` button in the Game Library, or…
    - In Settings, select the `Import/Export` option.²

<sup>&nbsp;&nbsp; This is essentially the same for [Importing ROMs](https://ithub.com/jasarien/Provenance/wiki/Importing-ROMs), with the difference of the `Cover Art` directory
<br><sup>&nbsp;&nbsp; …which will later be combined with `roms` as a universal `Imports` directory following the [Web Server Directory Restructure](https://github.com/jasarien/Provenance/issues/687) in [v2.0](https://github.com/jasarien/Provenance/milestone/2)</sup></sup>


### Web Server UI
3. On computer, go to the URL `http://[deviceip]` in the pop-up dialog.
4. Open the directory corresponding to your build…
    - `Cover Art` <sub>v1.4, previous</sub>
    - `Imports` <sub>1.5+</sub>
5. Upload your ROMs…
    - _`Upload Files…` button allows multiple file selections._
    - _Drag & Drop is also supported._

### WebDav Clients
3. On computer, open a WebDav Client…
    - macOS Finder: `Menu Bar` -> `Go` -> `Connect to server...`
4. Enter `http://[deviceip]:81`, connect as guest, and Finder will mount Provenance as a new drive.
5. Drag & Drop or Copy/Paste your files into:
    - `Cover Art` <sub>v1.4, previous</sub>
    - `Imports` <sub>1.5+</sub>

<sub>¹ Provenance:tvOS has Settings option for keeping the WebDav Server running in the background.</sup>

<sup>² [Exporting](https://github.com/jasarien/Provenance/wiki/Exporting-Files) files (ROMs, BIOS, Saves, Cover Art) is also supported in both of the above methods.</sup>

#### Mass Replacing

1. Store all your Custom Art files in one place with all the correct filename and format requirements completed for uploading.
2. Update all ROMs with custom art all in one drop single Drag & Drop into…
    - `Cover Art` <sub>v1.4, previous</sub>
    - `Imports` <sub>1.5+</sub>

<sub>* If your images do not have a matching ROM they will linger in the directory</sub>

&nbsp;
----

### Formatting

**ROM(s):**
```
[game].[romext]
```

**Image(s):**

```
[game].[romext].[imgext]
```
<sup>&nbsp; ↑ v1.4, previous</sup>
```
[game].[romext].[imgext]
or…
[game].[imgext]
```
<sup>&nbsp; ↑ v1.5+</sup>

# Custom Titles

2. In Provenance (iOS _only_), lightly tap and hold for long press on the ROM you want to apply the replacement.
3. Select `Paste Custom Artwork`. Done.

----

#### Known Issues:
- Custom Cover Art is not retained on Refresh Library option in Settings, _use at own risk._ (you can always Mass Upload all of your custom artwork in one drop if you are using the [Upload](#uploading) method (instead of [Pasting](#pasting)), which is recommended, especially for large Custom Art libraries.
- Uploading ROMs + Custom Cover Art in one _archive_ may not yield a replacement until next Provenance quit/launch is cycled.
- Uploading Cover Art _before_ ROMs may not yield a replacement until next Provenance quit/launch is cycled.
- [Mass uploading](#mass-replacing) Cover Art in a _single archive_ may or may not work (needs testing)…
- Custom Game Names are not currently considered when doing Refresh Library.
- Exhaustive web scraping fallbacks to additional sources is _not_ currently implemented.