<!--- Reference Links --------->

[wiki]: https://github.com/jasarien/Provenance/wiki
[installing]: https://github.com/jasarien/Provenance/wiki/Installing-Provenance
[importing-roms]: https://github.com/jasarien/Provenance/wiki/Importing-ROMs
[exporting-files]: https://github.com/jasarien/Provenance/wiki/Exporting-Files
[customizing-roms]: https://github.com/jasarien/Provenance/wiki/Customizing-ROMs
[issues-usage]: https://github.com/jasarien/Provenance/wiki/Issues-Usage
[releases-roadmap]: https://github.com/jasarien/Provenance/milestones?direction=asc&sort=title&state=open

[apple-developer-account]: https://developer.apple.com
[cydia-impactor-tutorial]: https://goo.gl/XYmnuP
[apple-ports]: https://support.apple.com/en-us/HT201736

<!------------------------------>

You have a couple of options to install Provenance on your device(s):

#### Installation Options:
- **[Side-Loading](#side-loading)** (with pre-built .ipa)
- **[Building](#building)** (from source, Xcode)

<sub><a id="requirements-footnote"></a>**Requires** _free_ [Apple Developer][apple-developer-account] account</sub><br>

##

#### Advanced Features:
- **[Enable Spotlight Searching](#enable-spotlight)** (for iOS)
- **[Enable TopShelf](#enable-topshelf)** (tvOS)

<sub><a id="advanced-requirements-footnote"></a> **Requires** _paid_ [Apple Developer][apple-developer-account] account</sub><br>

----

<sup>⚠️&nbsp; Please refer to the [Known Issues](#known-issues-alt) regarding Installation, and read [Issues Usage][issues-usage] before posting a new one.</sup><br>


<br>Side-Loading
================

Pre-built .ipa releases are available via [Releases](https://github.com/jasarien/Provenance/releases) and need to be re-signed using your own developer profile(s) when installing, using a tool such as [Cydia Impactor](http://www.cydiaimpactor.com/).° ([Instructions][cydia-impactor-tutorial])

<sub>° Free [Apple iOS Developer][apple-developer-account] account is still required at a minimum.</sub>


<br>Building
============



### [Building Provenance](#building-provenance)
1. **[Download Source](#downloading-source)**
2. **[Build to Device](#build-to-device)** (Xcode)
3. (Optional) **[Enable Advanced Features](#advanced-features)**

#### <a id="building-requirements-footnote"></a>Requirements:

1. macOS 10.12+
2. Xcode 8+
3. iOS 10 / tvOS 10 SDKs
4. Free [Apple Developer Account](http://developer.apple.com)
5. Connections:
    - iPhone / iPad: Lightning → USB-A / USB-C cable°
    - Apple TV 4: USB-C → USB-C / USB-C cable°
    - Apple TV 4K: WiFi ([Instructions](…))

<sub>° Depends on which [ports][apple-ports] you have.</sub>


<br>Building Provenance
-------------------

### Download Options
- [⬇️](#download-zip) · [**Download**](#download-zip) as `.zip`
- [![github-favicon-21x17]](#clone) · [**Clone**](#clone)
  - [![github-destkop-21x17]](#github-desktop) · [GitHub Desktop](#github-desktop)
  - [![xcode-21x14]](#xcode) · [Xcode](#xcode)
  - [![tower-21x17]](#tower) · [Tower](#tower)
  - [![terminal-21x17]](#terminal) · [Terminal](#terminal) using `git` 


<br><br>

----


#### <a id="known-issues-alt"></a>⚠️&nbsp; Known Issues:
- Sometimes _loose_ `.bin` for CD-based game files are picked up as Sega Genesis/MegaDrive ROMs. Please refer to [Multi-file ROMs](#multi-file-roms) and [Multi-disc Games](#multi-disc-game).
- Failed checksum ROMs (translations, hacks, etc…) will not be matched automatically.
- Exhaustive meta data web-scraping fallbacks to additional sources for meta data are _not_ currently implemented.
- Uploading ROMs + [Custom Cover Art][customizing-roms] in one _archive_ may not yield a replacement until next Provenance quit/launch is cycled.


<!--- Reference Images --------->

[github-destkop-21x17]: https://user-images.githubusercontent.com/3118097/37563567-dbbdcc18-2a40-11e8-9746-aebb621cc4c5.png
[github-favicon-21x17]: https://user-images.githubusercontent.com/3118097/37563579-3d844ff8-2a41-11e8-8356-ec51965dee98.png
[terminal-21x17]: https://user-images.githubusercontent.com/3118097/37563629-48ec3f26-2a42-11e8-9fd8-784e9e830ebe.png
[tower-21x17]: https://user-images.githubusercontent.com/3118097/37563630-4903ebbc-2a42-11e8-888a-09a94fc0058d.png
[xcode-21x14]: https://user-images.githubusercontent.com/3118097/37563631-491c9f5e-2a42-11e8-8bdd-b875f7718c18.png

