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
[apple-xcode]: https://itunes.apple.com/us/app/xcode/id497799835
[apple-ports]: https://support.apple.com/en-us/HT201736

[master-zip]: https://github.com/jasarien/Provenance/archive/master.zip
[dev-branch]: https://github.com/jasarien/Provenance/tree/develop
[branches]: https://github.com/jasarien/Provenance/branches

<!------------------------------>

You have a couple of options to install Provenance on your device(s):

#### Installation Options:
- **[Side-Loading](#side-loading)** (with pre-built .ipa)
- **[Building](#building)** (from source, Xcode)

<sub><a id="requirements-footnote"></a>**Requires** _free_ [Apple Developer][apple-developer-account] account</sub><br>

##

#### Advanced Features:
- **[Enable Spotlight Searching](#enable-spotlight)** · for iOS
- **[Enable TopShelf](#enable-topshelf)** · for tvOS

<sub><a id="advanced-requirements-footnote"></a> **Requires** _paid_ [Apple Developer][apple-developer-account] account</sub><br>

----

<sup>⚠️&nbsp; Please refer to the [Known Issues](#known-issues-alt) regarding Installation, and read [Issues Usage][issues-usage] before posting a new one.</sup><br>


<br>Side-Loading
================

Pre-built .ipa releases are available via [Releases](https://github.com/jasarien/Provenance/releases) and need to be re-signed using your own developer profile(s) when installing, using a tool such as [Cydia Impactor](http://www.cydiaimpactor.com/).° ([Instructions][cydia-impactor-tutorial])

<sub>° Free [Apple iOS Developer][apple-developer-account] account is still required at a minimum.</sub><br>


<br>Building
============



### Build from Source:
1. **[Get Source](#get-source)**
2. **[Build to Device](#build-source)** (Xcode)
3. (Optional) **[Enable Advanced Features](#advanced-features)**

#### <a id="building-requirements-footnote"></a>Requirements:

- macOS 10.12+
- [Xcode][apple-xcode] 8+
- iOS 10 / tvOS 10 SDKs
- Free [Apple Developer Account](http://developer.apple.com)
- Connections:
  - iPhone / iPad: Lightning → USB-A / USB-C cable¹
  - Apple TV 4: USB-C → USB-C / USB-C cable¹
  - Apple TV 4K: WiFi² ([Instructions](…))

<sub>¹ Depends on which [ports][apple-ports] you have.</sub><br>
<sup>² USB ports have been discontinued on Apple TV 4K+, and will have to be paired to Xcode over WiFi.</sup><br>


<br>Get Source
--------------

#### Source Options
- [⬇️](#download) · [**Download**](#download) as `.zip`
- [🔃](#clone) · [**Clone**](#clone) using…
  - [![github-destkop-21x17]](#github-desktop) · [GitHub Desktop](#github-desktop)
  - [![xcode-21x14]](#xcode) · [Xcode](#xcode)
  - [![tower-21x17]](#tower) · [Tower](#tower)
  - [![terminal-21x17]](#terminal) · [Terminal](#terminal) using `git` 

#

### Download
The simplest way to get the source is to download directly to your computer from GitHub. However you will have to update and redownload manually…
1. ⬇️ · Download .zip ([master.zip][master-zip])[¹](#download-footnote)

![github-download]
<a id="download-footnote"></a>
2. [Continue…](#build-source)

<sub>¹ **Contributors:** Alternatively, you could build the [develop][dev-branch] or feature [branches][branches], but is unsupported—***do not*** post new issues for these unless submitting PRs or beta-testing.</sub><br>
<sup>&nbsp;&nbsp;If building from a dev or feature branch, we _will not_ be held responsible for any loss of your game data! Do ***at your own risk!*** …and back up your files.</sub><br>

#

### Clone

#### GitHub Desktop
1. _(Walkthrough coming soon…)_
2. [Continue…](#build-source)
#

#### Xcode
1. _(Walkthrough coming soon…)_
2. [Continue…](#build-source)

#

#### Tower
1. _(Walkthrough coming soon…)_
2. [Continue…](#build-source)

#

#### Terminal
1. In Terminal, type: `git clone https://github.com/jasarien/Provenance.git` and hit Enter…
2. [Continue…](#build-source)



<br>Build Source
----------------

  ![finder-xcworkspace-file]

1. Open the Provenance Xcode workspace: `Provenance.xcworkspace`
2. Open Xcode Preferences → Accounts tab: Sign in to you developer account.

![xcode-project-settings]

3. In Project Settings, choose a target to edit:
    - Provenance (iOS)…
    - ProvenanceTV (tvOS)…
4. Change the Bundle ID(s) to something unique.
5. Select your Development Team
6. Select `Provenance-Release` from the Scheme Menu
7. Connect your device(s):
    - iPhone / iPad: Lightning → USB-A / USB-C cable¹
    - Apple TV 4: USB-C → USB-C / USB-C cable¹
    - Apple TV 4K: WiFi² ([Instructions](…))
8. Select your device from the Device Menu
9. Hit the `▶︎` (Run) button.
    - If no signing identities are found, just press `Fix it` and re-build.
10. Provenance will compile and run on your iOS device. Stop. _Done._

<sub>If you receive errors such as missing files, or unable to find built products, please ensure your build location is set to Xcode's default in Xcode → Preferences → Locations.</sub><br>

#

### Advanced Features

#### Enable TopShelf/Spotlight

1. Add a new App Group to your [Apple developer portal][apple-developer-account]
2. Enable App Groups on the target(s), and specify an App Group ID…
    - Spotlight (iOS)
      - `Provenance Project → Provenance → Capabilities → App Groups`
      - `Provenance Project → Spotlight → Capabilities → App Groups`
    - TopShelf (tvOS)
      - `Provenance Project → Provenance TV → Capabilities → App Groups`
      - `Provenance Project → TopShelf → Capabilities → App Groups`

![xcode-appconstants]

3. Define the value for `PVAppGroupId` in `PVAppConstants.swift` with your app group.
4. Hit the `▶︎` (Run) button to [build](#build-source) to your device.


<br>Updating
------------

#### Update Options
- [⬇️](#re-download-zip) · [**Re-Download**](#re-download-zip) `.zip`
- [🔃](#pull) · [**Pull**](#pull) latest changes using…
  - [![github-destkop-21x17]](#github-desktop) · [GitHub Desktop](#update-with-github-desktop)
  - [![xcode-21x14]](#xcode) · [Xcode](#update-with-xcode)
  - [![tower-21x17]](#tower) · [Tower](#update-with-tower)
  - [![terminal-21x17]](#terminal) · [Terminal](#terminal) using `git` 

#

### Re-download
1. Delete Provenance folder
2. Repeat the steps in [Download](#download)

#

### Pull

#### Update with GitHub Desktop
Coming…

#

#### Update with Xcode
Coming…

#

#### Update with Tower
Coming…

#

#### Update with Terminal
1. Run the following command from within the Provenance source folder:
```
git pull origin master
```

2. If you've made changes, git will tell you that you your changes would be overwritten by the merge. The easiest way around this is to reset the repo and pull, and then make your changes again (since the only change you should be making is to the Bundle IDs and appgroups…this shouldn't be an issue).

```
git stash
git reset --hard HEAD
git pull origin master
git stash pop
```

<sub>° If all else fails, delete the Provenance folder and [start over](#get-source).</sub><br>

<br><br>


----


#### <a id="known-issues-alt"></a>⚠️&nbsp; Known Issues:
- Stuttering sound or app lag, probably means you built the debug version by mistake (app will be named `Prov Debug` on Home Screen and the version displayed in Settings will be `DEBUG`)… If so, Re-build using `Provenance-Release` option in Xcode.


<!--- Reference Images --------->

<!--- Icons -------------------->
[github-destkop-21x17]: https://user-images.githubusercontent.com/3118097/37563567-dbbdcc18-2a40-11e8-9746-aebb621cc4c5.png
[github-favicon-21x17]: https://user-images.githubusercontent.com/3118097/37563579-3d844ff8-2a41-11e8-8356-ec51965dee98.png
[terminal-21x17]: https://user-images.githubusercontent.com/3118097/37563629-48ec3f26-2a42-11e8-9fd8-784e9e830ebe.png
[tower-21x17]: https://user-images.githubusercontent.com/3118097/37563630-4903ebbc-2a42-11e8-888a-09a94fc0058d.png
[xcode-21x14]: https://user-images.githubusercontent.com/3118097/37563631-491c9f5e-2a42-11e8-8bdd-b875f7718c18.png

<!--- Tutorial Images ---------->
[finder-xcworkspace-file]: https://user-images.githubusercontent.com/3118097/37563995-73fdd65e-2a4a-11e8-949f-5aa8351dcbb2.png
[github-download]: https://user-images.githubusercontent.com/3118097/37564285-dae899e4-2a4f-11e8-8c15-04147d66fb2c.png
[xcode-project-settings]: https://user-images.githubusercontent.com/3118097/37565099-de051fac-2a5f-11e8-8e41-f96dfacf1a9c.png
[xcode-appconstants]: https://user-images.githubusercontent.com/3118097/37565204-feb06084-2a61-11e8-980e-39f10f0d3a05.png