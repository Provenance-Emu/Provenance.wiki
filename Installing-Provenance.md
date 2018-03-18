<!--- Reference Links --------->

[installing]: https://github.com/jasarien/Provenance/wiki/Installing-Provenance
[importing-roms]: https://github.com/jasarien/Provenance/wiki/Importing-ROMs
[exporting-files]: https://github.com/jasarien/Provenance/wiki/Exporting-Files
[customizing-roms]: https://github.com/jasarien/Provenance/wiki/Customizing-ROMs
[issues-usage]: https://github.com/jasarien/Provenance/wiki/Issues-Usage
[releases-roadmap]: https://github.com/jasarien/Provenance/milestones?direction=asc&sort=title&state=open

[apple-developer-account]: https://developer.apple.com
[cydia-impactor-tutorial]: https://goo.gl/XYmnuP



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

<sup>° Free [Apple iOS Developer][apple-developer-account] account is still required at a minimum.</sup>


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
    - iPhone / iPad: Lightning → USB-A / USB-C cable
    - Apple TV 4: USB-C → USB-C / USB-C cable
    - Apple TV 4K: WiFi ([Instructions](…))


Building Provenance
-------------------

### Download Options
- [⬇️](#download-zip) · [**Download**](#download-zip) as `.zip`
- [![github-favicon-21x17]](#clone) · [**Clone**](#clone)
  - [![github-destkop-21x17]](#github-desktop) · [GitHub Desktop](#github-desktop)
  - [![xcode-21x14]](#xcode) · [Xcode](#xcode)
  - [![tower-21x17]](#tower) · [Tower](#tower)
  - [![terminal-21x17]](#terminal) · [Terminal](#terminal) using `git` 

You should always checkout the latest source code from git so that you benefit from the latest bug fixes and features. You can download from the releases page if you don't want to or can't use Git for whatever reason, but just know that those releases will likely be out of date. Open Terminal and type:

`git clone https://github.com/jasarien/Provenance.git`

### Updating Previous Checkouts

If you've already cloned the repo and just want to update, run the following command from within the Provenance source folder:

`git pull origin master`

If you've made changes, git will tell you that you your changes would be overwritten by the merge. The easiest way around this is to reset the repo and pull, and then make your changes again, (since the only change you should be making is to the Bundle ID, this shouldn't be an issue).

```
git stash
git reset --hard HEAD
git pull origin master
git stash pop
```

If all else fails, delete the Provenance folder and start over. Git is hard if you don't know what you're doing, and I could fill an entire page with git commands, but cloning from scratch is by far the easiest and fastest option when things go wrong.

Alternatively, you could use a GUI Git client, like [Github Desktop](https://desktop.github.com/) - but I've never used it so I can't provide instructions.

Building for iOS
----------------

- Open the Provenance Xcode workspace (the white icon, not the blue icon). ![workspace](http://d.pr/i/1a1kH+)
- Open Xcode preferences, and from the Accounts tab, sign in with your developer account.
- From the project settings, select your Development Team and update the bundle ID to something unique. ![team](http://d.pr/i/1bhdg+)
- Select **'Provenance-Release'** from the Scheme menu
- Select your connected iOS device from the device menu
- Hit the Run button.
- You might see a message saying there are no signing identities found. Just press "Fix it" and rebuild.
- Provenance will compile and run on your iOS device.
- Close Provenance and unplug your device, you're done. Enjoy!

If you receive errors such as missing files, or unable to find built products, please ensure your build location is set to Xcode's default in Xcode > Preferences > Locations.

#### Spotlight Search: ####

_Requires Apple Developer account_
Similar to TopShelf configuration for tvOS

* Add a new App Group to your Apple developer portal at https://developer.apple.com
* Enable App Groups on the Spotlight target, and specify an App Group ID
* Provenance Project -> Spotlight Target -> Capabilities Section -> App Groups
* Enable App Groups on the Provenance iOS target, using the same App Group ID
* Define the value for PVAppGroupId in PVAppConstants.swift to that App Group ID


Building for tvOS
-----------------

You will need a `USB-C -> USB-A` cable to connect the Apple TV to your Mac, unless you have a new Macbook, with a USB-C port, in which case you'll need a `USB-C -> USB-C` cable.

- Follow the steps above, except choose the "ProvenanceTV-Release" target and select your Apple TV from the devices list.
- Change the bundle identifier for the Top Shelf target too. (Like you did for the main app target above).

A note for Xcode 8:
- You will need to update the bundle identifier for ProvenanceTV and TopShelf. If a build fails due to not updating both properly, you will need to select Product -> Clean and rebuild after updating.

#### TopShelf: ####

_Requires Apple Developer account_
Similar to Spotlight configuration for iOS

* Add a new App Group to your Apple developer portal at https://developer.apple.com
* Enable App Groups on the TopShelf target, and specify an App Group ID
* Provenance Project -> TopShelf Target -> Capabilities Section -> App Groups
* Enable App Groups on the Provenance TV target, using the same App Group ID
* Define the value for PVAppGroupId in PVAppConstants.swift to that App Group ID


Optimizations
-------------

Selecting the `-Release` schemes ensures that Provenance is built with the required optimizations to make it nice and snappy when playing your favourite games. If you build with the non `-Release` scheme then Provenance will be laggy, stuttery and have bad audio.


Updating
--------

If you already have Provenance installed and you want to get the new features or bug fixes, follow the steps above for updating your source, and then build to your device as normal. The only caveat is that you need to use the same Bundle ID when updating as you set when you first installed. If you don't you'll end up installing two versions of Provenance side-by-side.

If you installed Provenance from somewhere else, eg. iEmulators or BuildStore, you'll need to get an update from them, since they will have used a particular Bundle ID.

### Provisioning profile expiration

If you're on a free Apple Developer account, your provisioning profile will only be valid for a short period of time. At this time of writing (Nov 2016), it's set to 7 days. When your profile expires, [Provenance will not boot ](https://github.com/jasarien/Provenance/issues/460) anymore until you rebuild or resign the application.

This can't be circumvented except by getting a paid account, which lets you sign an app for a whole year.

Rebuilding the app on top of your old build (without removing it first and by using the same BundleID as you did originally) will allow you to keep all your settings and ROMs intact.


<!--- Reference Images --------->

[github-destkop-21x17]: https://user-images.githubusercontent.com/3118097/37563567-dbbdcc18-2a40-11e8-9746-aebb621cc4c5.png
[github-favicon-21x17]: https://user-images.githubusercontent.com/3118097/37563579-3d844ff8-2a41-11e8-8356-ec51965dee98.png
[terminal-21x17]: https://user-images.githubusercontent.com/3118097/37563629-48ec3f26-2a42-11e8-9fd8-784e9e830ebe.png
[tower-21x17]: https://user-images.githubusercontent.com/3118097/37563630-4903ebbc-2a42-11e8-888a-09a94fc0058d.png
[xcode-21x14]: https://user-images.githubusercontent.com/3118097/37563631-491c9f5e-2a42-11e8-8bdd-b875f7718c18.png

<!------------------------------>