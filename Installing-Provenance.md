<!--- Reference Links --------->
[wiki]: https://github.com/Provenance-Emu/Provenance/wiki
[installing]: https://github.com/Provenance-Emu/Provenance/wiki/Installing-Provenance
[quickguide]: https://github.com/Provenance-Emu/Provenance/wiki/Installing-Provenance:-Quick-Guide

[importing-roms]: https://github.com/Provenance-Emu/Provenance/wiki/Importing-ROMs
[restoring-files]: https://github.com/Provenance-Emu/Provenance/wiki/Restoring-Files
[customizing-roms]: https://github.com/Provenance-Emu/Provenance/wiki/Customizing-ROMs
[virtualizing-macos]: https://github.com/Provenance-Emu/Provenance/wiki/Virtualizing-macOS
[releases]: https://github.com/Provenance-Emu/Provenance/releases
[builds]: https://builds.provenance-emu.com/

[issues-usage]: https://github.com/Provenance-Emu/Provenance/wiki/Issues-Usage
[releases-roadmap]: https://github.com/Provenance-Emu/Provenance/milestones?direction=asc&sort=title&state=open

[discord-general]: https://discord.gg/4TK7PU5
[discord-help]: https://discord.gg/NhzgrXh

[apple-developer-program]: https://developer.apple.com/programs/
[free-apple-developer-account]: https://9to5mac.com/2016/03/27/how-to-create-free-apple-developer-account-sideload-apps/
[apple-id]: https://appleid.apple.com/
[cydia-impactor]: http://www.cydiaimpactor.com/
[ios-app-signer]: https://dantheman827.github.io/ios-app-signer/
[ios-app-signer-instructions]: https://dantheman827.github.io/ios-app-signer/#tab-bar
[appsigner-io]: https://appsigner.io/
[apple-configurator]: https://support.apple.com/apple-configurator
[apple-xcode]: https://itunes.apple.com/us/app/xcode/id497799835
[apple-ports]: https://support.apple.com/en-us/HT201736
[atv4k-xcode]: http://www.redmondpie.com/how-to-wirelessly-connect-apple-tv-4k-to-xcode-on-mac/
[github-ssh-guide]: https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/

[master-zip]: https://github.com/Provenance-Emu/Provenance/archive/master.zip
[dev-branch]: https://github.com/Provenance-Emu/Provenance/tree/develop
[branches]: https://github.com/Provenance-Emu/Provenance/branches
[carthage]: https://github.com/Carthage/Carthage/
[fastlane]: https://fastlane.tools
[rbenv]: https://github.com/rbenv/rbenv

[homebrew]: https://brew.sh/
[rvm]: https://rvm.io/
[tower]: https://www.git-tower.com/mac/

<!------------------------------>
To install Provenance or update your existing installation follow one of the official guides below.

- [▶️](#full-guide)&nbsp; **[Full Guide](#full-guide)**
- [⏩][quickguide]&nbsp; **[Quick Guide][quickguide]** (*experienced* users only)

----

# <a id="full-guide"></a>Installing Provenance: Full Guide

- [⬇️](#installing-alt)&nbsp; **[Installing](#installing-alt)** · initial installation
- [🔄](#updating)&nbsp; **[Updating](#updating)** · update existing installation

<sup>💢&nbsp; If you get stuck, check out [Troubleshooting](#troubleshooting-alt).</sup><br>
<sup>⚠️&nbsp; Please refer to the [Known Issues](#known-issues-alt) regarding Installation, and read [Issues Usage][issues-usage] before posting new ones.</sup><br>

<a id="installing-alt"></a>Installing
----------
There are two approved methods to install Provenance: The easiest—or novice—method is to *side-load* an official prebuilt `.ipa` file to your device(s), however this is only available for stable releases. The more advanced method (and only official way to install the current beta) is to *build from source* directly to your device(s).

#### Installation Options:
- [⤵️](#side-loading)&nbsp; **[Side-Loading](#side-loading)** · using _official_ pre-built .ipa
- [▶️](#building)&nbsp; **[Building](#building)** · from latest source

<sub>🚫&nbsp; Side-loading from 3rd party sources ***is not*** supported.</sub><br> 
<sub><a id="requirements-footnote"></a>♿️&nbsp; **Requires** _<u>free</u>_ [Apple Developer][free-apple-developer-account] account, but expires _every 7 days_, requiring reloading/rebuilding.</sub><br> 

#

#### Advanced Features:
- **[Enable Spotlight Searching](#advanced-features-full)** · for iOS
- **[Enable TopShelf](#advanced-features-full)** · for tvOS

<sub><a id="advanced-requirements-footnote"></a>🛂&nbsp; **Requires** _<u>paid</u>_ [Apple Developer][apple-developer-program] account</sub><br><br>

Side-Loading
================
Prebuilt `.ipa` releases are available via [Releases][releases] and ***must*** be re-signed using your own developer profile(s).

#### Side-loading Options:
- [🔨](#cydia-impactor)&nbsp; **[Cydia Impactor](#cydia-impactor)** · macOS/Windows
- [🖋](#ios-app-signer)&nbsp; **[iOS App Signer](#ios-app-signer)** · macOS + Xcode a/o Configurator

<sub>♿️&nbsp; _<u>Free</u>_ [Apple Developer][free-apple-developer-account] account _**required**_ at a minimum.</sub><br>
<sub>🚫&nbsp; Side-loading from 3rd party sources ***is not supported***.</sub><br> 
<sub>💢&nbsp; If you get stuck, check out [Troubleshooting](#troubleshooting-alt).</sub><br>

### Cydia Impactor

1. Download a [Release][releases] or [Prerelease][builds] of Provenance.
2. Download and launch [Cydia Impactor][cydia-impactor].
3. Connect your device (you may need to launch iTunes and choose `Trust…` when it pops up).<a id="impactor-step-4"></a>
4. Select your device in Impactor.<a id="impactor-step-5"></a>
5. Drag & drop `.ipa` file onto Impactor.
6. Enter your Apple ID.
7. If *not* using 2-Factor Authentication, enter your account password, otherwise…
    1. *(If you haven't yet),* login to your [Apple ID][apple-id] online and `Generate` an App-Specific Password, under Security section (and write it down somewhere for later use).
        ![appleid-2factor-generate]
    2. Enter your App-Specific Password in Cydia Impactor, verbatim.
    - ⚠️ If it fails to verify code signature, try resigning the .ipa with…
         - Web: [appsigner.io][appsigner-io] (free devs only)
         - macOS (only): [iOS App Signer][ios-app-signer] <br>—return to [step 5](#impactor-step-5).
    - Bundle ID: `com.[change-this].provenance` <br><sup>*Replace `[change-this]` with something unique like your username.*</sup><br>
    - 🚸 If Impactor still fails, try [Option 2](#ios-app-signer) (macOS only).
9. On device: Go to `Settings` → `General` → `Profiles & Device Management`, tap on your certificate and then `Trust`
10. _Done._ (If using a free developer account, repeat from [step 4](#impactor-step-4) after it ***expires in 7 days***)

### iOS App Signer

1. Download a [Release][releases] or [Prerelease][builds] of Provenance.
2. Download and launch [iOS App Signer][ios-app-signer].
3. Select `.ipa` file and resign it to yourself, selecting the Provenance Bundle ID you've used in the past if you have one already have one. If you don't have one, try creating one here if it lets you or proceed to step 4 and return to this. <a id="ios-app-signer-step-4"></a>
    - Bundle ID: `com.[change-this].provenance` <br><sup>*Replace `[change-this]` with something unique like your username.*</sup><br>
4. Connect your device. If you haven't yet, register your device to your Apple ID in Xcode. Easiest way to do this is to make dummy app in Xcode and have it automatically create the provisioning when you enter your Bundle ID  ([Example][ios-app-signer-instructions]).
5. Install:
    - [Xcode][apple-xcode]: Window → Devices and Simulators: Select your device. Drop the new `.ipa` file onto Installed Apps.
    - [Configurator][apple-configurator]: Double-click your device → Apps: Drop the new `.ipa` file here.
6. _Done._ (If using a free developer account, repeat from [step 4](#ios-app-signer-step-4) after it ***expires in 7 days***)


<br>Building
============
To get the very latest in-development build, you will need to build from source with Xcode. There are no shortcuts. Provenance is a large project with required dependencies and submodules that help enable efficient development. Check that you meet the requirements. Follow each and every step. Make no assumptions. **Do not** skip *anything*.

<sub>⚠️&nbsp; The beta is in active-development.</sub><br>
<sub>🛑&nbsp; DO NOT use the beta in place of a release and expect to use it without issues, losing your saves, or bugs.</sub><br>

### Build from Source:

1. **[Get Source](#get-source)**
2. **[Setup](#setup)** (install requirements and dependencies)
3. **[Build Source](#build-source)** to device (Xcode)
4. *(Optional)* **[Enable Advanced Features](#advanced-features)**

<!--- 
2. **[Install Requirements](#install-requirements)** 
3. **[Install Dependencies](#install-dependencies)** 
--->

#### <a id="building-requirements-footnote"></a>Requirements:

- macOS 10.13.6+ 
  - on a Mac, Hackintosh or virtual machine ([Virtualizing macOS][virtualizing-macos])
- [Xcode][apple-xcode] 10+
- iOS 10+ a/o tvOS 10+ SDKs
- <u>Free</u> [Apple Developer Account][free-apple-developer-account] (at a minimum)
- [Homebrew][homebrew]
- [RVM][rvm]
- Connections:
  - iPhone / iPad: &nbsp; `Lightning` → `USB-A / USB-C` cable¹
  - Apple TV 4: &nbsp;&nbsp;&nbsp;&nbsp; `USB-C` → `USB-A / USB-C` cable¹
  - Apple TV 4K: &nbsp;&nbsp; `WiFi`² ([Instructions][atv4k-xcode])

<sub>¹ Depends on which [ports][apple-ports] you have. WiFi can be setup after.</sub><br>
<sub>² USB ports have been discontinued on Apple TV 4K+.</sub><br>
<sub>💢&nbsp; If you get stuck, check out [Troubleshooting](#troubleshooting-alt).</sub><br>

<br>Get Source
--------------

#### Source Options

- [🔃](#clone)&nbsp; [**Clone**](#clone) using…
  - [![terminal-21x17]](#terminal)&nbsp; [Terminal](#terminal)
  - [![tower-21x17]](#tower)&nbsp; [Tower](#tower)

<!---
  - [![github-desktop-21x17]](#github-desktop)&nbsp; ~GitHub Desktop~
  - [![xcode-21x14]](#xcode)&nbsp; ~Xcode~
- [⬇️](#download)&nbsp; ~~Download~~
--->

### Clone

Cloning is how you pull the source code from GitHub. The primary way to do this is using Terminal; However, if you're a developer or familiar with powerful git clients like Tower, this is also an option as long as you enable for initializing submodules.

#### Terminal

The Terminal app can be found in: */Applications/Utilities*

![get-source-terminal-gif]

1. Make sure you have the latest version of the Xcode command-line tools installed:<br>`xcode-select --install`
2. *(Optional)* Choose an install directory with `cd [path]`<br> 
   <sup>(can drag & drop a folder on Terminal after `cd` to get directory path)</sup><br> 
3. Download source with
    - HTTPS: `git clone --recurse-submodules -j4 https://github.com/Provenance-Emu/Provenance.git`
5. [Continue to Setup…](#setup)

<!----
#

#### GitHub Desktop
1. _(Walkthrough coming soon…)_
2. [Continue to Setup…](#setup)
#

#### Xcode
1. _(Walkthrough coming soon…)_
2. [Continue to Setup…](#setup)
--->

#

#### Tower
Tower is a powerful commercial git client that can automate a lot of the tasks you'd otherwise be using commandline for, such as stashing changes. It is however, *not free.*

1. Purchase/Download [Tower][tower]
2. Launch Tower and Add Your Service Account: `GitHub`
3. *(Optional)* In Menubar: Select `Tower` → `Preferences` (or use `⌘,` shortcut):
    - Set a 'default directory for clone repositories' such as `~Documents/GitHub`
3. In Menubar: Select `File` → `Clone Git Repository` (or use `⌃⌘C` shortcut):
    - Remote URL: `https://github.com/Provenance-Emu/Provenance.git`<br>
    - ☑️ Initialize Submodules
6. [Continue to Setup…](#setup)
#

#### ~~Download~~
🚫 Due to the inclusion of submodules this method no longer works. **Do not** manually download source as `.zip`…
<!---
The simplest way to get the source is to download the .zip directly to your computer from GitHub. However, you will have to update/re-download manually, and reapply bundle and entitlement changes.

![github-download]
1. [⬇️][master-zip]&nbsp; Download .zip ([master.zip][master-zip])
2. [Continue to Setup…](#setup)
--->

<sub>⚠️&nbsp; If building from active develop branch, we _will not_ be held responsible for any loss of your game data! Install ***at your own risk!*** …and back up your files.</sub><br>

<br>Setup
------------------------

Using Terminal¹ install the following requirements. If already set up, skip to [Build Source](#build-source).

### Install Requirements
1. Install **[Homebrew][homebrew]** *(if you don't have it)*:<br>
    ```sh
    /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
    ```
2. Install [RVM][rvm]:
    ```sh
    \curl -sSL https://get.rvm.io | bash -s stable --ruby
    source ~/.rvm/scripts/rvm
    ```

### First-time Setup
1. Navigate to the 'Provenance' directory with: `cd [path]`<br>
   <sup>(can drag & drop a folder on Terminal after `cd` to get directory path)</sup><br> 

2. Install Submodules, Setup & Launch

    ```sh
    make setup
    make open
    ```
5. [Continue to Build Source…](#build-source) 

<sub>¹ The Terminal app can be found in: */Applications/Utilities*</sub><br>

----

You can get a list of all commands by running…

```sh
make help
```

<sub>💢&nbsp; If you get stuck, check out [Troubleshooting](#troubleshooting-alt).</sub><br>

<!---
<br>Install Requirements
------------------------
This method has been replaced and simplified with [makefile](#install-requirements) Using Terminal¹ install the following requirements. If already installed, skip to [Install Dependencies](#install-dependencies).

1. <a id="install-homebrew"></a>Install **[Homebrew][homebrew]** *(if you don't have it)* with:<br>
    ```sh
    /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
    ```
2. <a id="install-carthage"></a>Install **[Carthage][carthage]** via Homebrew with: `brew install carthage`
3. <a id="install-fastlane"></a>Install **[Fastlane][fastlane]** via Homebrew with: `brew cask install fastlane`
4. <a id="install-rbenv"></a>*(Optional/Recommended)* Install **[rbenv][rbenv]** via Homebrew:
    1. `brew install rbenv`
    2. `rbenv init` and follow instructions
    3. Verify installation: `rbenv install --list`
5. <a id="install-ruby"></a>*(Optional/Recommended)* Install/Upgrade latest Ruby 2.X via rbenv: `rbenv install 2.5.1`
6. Activate rbenv Ruby: `rbenv global 2.5.1`
7. (If needed) Add the following to your bash file via `nano ~/.bash_profile` (save with Write Out `^O`):
    ``` sh
    export PATH="$HOME/.fastlane/bin:$PATH"
    eval "$(rbenv init -)"
    ```
7. <a id="install-bundle"></a>Close and re-open Terminal, Install bundle via gem: `gem install bundle`
8. [Continue…](#install-dependencies)

<sub>¹ The Terminal app can be found in: */Applications/Utilities*</sub><br>


<br>Install Dependencies
------------------------
Using Terminal¹ install the following dependencies. 

1. Navigate to the 'Provenance' directory with: `cd [path]`<br>
   <sup>(can drag & drop a folder on Terminal after `cd` to get directory path)</sup><br> 
2. Install gems: `bundle install`
3. Bootstrap (select one):
    - `bundle exec fastlane carthage_bootstrap` - ALL or…
    - `bundle exec fastlane carthage_bootstrap_ios` - iOS _only_
    - `bundle exec fastlane carthage_bootstrap_tvos` - tvOS _only_
4. [Continue…](#build-source)

<sub>¹ The Terminal app can be found in: */Applications/Utilities*</sub><br>
<sub>💢&nbsp; If you get stuck, check out [Troubleshooting](#troubleshooting-alt).</sub><br>
--->

<br>Build Source
----------------
1. Open the Provenance Xcode workspace: ![xcode-workspace-21x17] `Provenance.xcworkspace`<br>
<sub>⚠️&nbsp; **Do not** use the .xcodeproj file or you will have build errors!</sub><br><br>
    ![finder-xcworkspace-file]
2. Go to Preferences via Menubar: `Xcode` → `Preferences` or use `⌘,` shortcut.
    - Select Accounts tab.
    - Click `+`
    - Sign in with your personal or developer Apple ID. If you don't have one, click `Create Apple ID` or go to [appleid.apple.com][apple-id].<br>
<sub>⚠️ At minimum, sign up as a <u>*free*</u> [Apple Developer][free-apple-developer-account] and do no more than agree to the terms.</sub><br>
<sub>🛑 DO NOT enroll to join the Developer Program or you will be locked into a *Pending* payment state, unable to code-sign unless you pay or contact Apple to cancel the enrollment.</sub><br>
    ![xcode-prefs-sign-in-gif]
3. <a id="build-3"></a>In Project Settings, edit *all* of the targets for your device:
    - iOS
      - **Provenance**
      - **Spotlight**
      - **ProvenanceShared**
      - **ProvenanceSharedTests**
    - tvOS
      - **ProvenanceTV**
      - **TopShelf**
      - **ProvenanceShared-tvOS**
      <br><br>
    1. Change the Bundle IDs for your target by replacing only `provenance-emu` with something unique to you (like your username), and use the same replacement for *all* of your targets and *all* subsequent updates.<br>
<sub>🏍&nbsp; You can install "sidecar" for testing by using a different bundle ID than your previous/main install.</sub><br><br>
    ![xcode-project-settings-general-gif]<br>
    <sup>⚠️&nbsp; .gif outdated, refer to text instructions.</sub><br>
    2. If using a free Apple Developer account, **Turn OFF** these Capabilities for *all* targets:
        - ![xcode-snippet-offSwitch]&nbsp; App Groups 
        - ![xcode-snippet-offSwitch]&nbsp; iCloud
        - ![xcode-snippet-offSwitch]&nbsp; Multipath
        - ![xcode-snippet-offSwitch]&nbsp; Push Notifications
        - ![xcode-snippet-offSwitch]&nbsp; Siri
    3. Turn on `☑️Automatically manage signing` and select your Development Team for your targets.<br><br>
    ![xcode-snippet-team]<br><br>
4. Select a `-Release` profile from the Scheme Menu and connect your device(s) and select in the Destination Menu:<br><br>
    ![xcode-snippet-release-iOS]<br>
    ![xcode-snippet-release-tvOS]<br><br>
5. If you are…
    - Paid Apple Developer: [Continue to Enable Advanced Features…](#advanced-features-full)
    - Free Apple Developer: Hit the `▶︎` (Run) button.
6. Provenance will compile and run on your device. Unless testing, hit `◼︎` (Stop). _Done._

<sub>💢&nbsp; If you get stuck, check out [Troubleshooting](#troubleshooting-alt).</sub><br>
<br>

### <a id="advanced-features-full"></a>Advanced Features

<sub>⚠️ **Requires** a _<u>paid</u>_ [Apple Developer][apple-developer-program] account.</sub><br>

1. If you haven't made one previously, add a new App Group ID: `group.[change-this].provenance` to your [Apple Developer][apple-developer-program] portal, or continue to next step and see if it allows you to add an App Group ID automatically when using `+` in App Groups.
2. [Re-]enable Capabilities on your target(s), with the following settings:
    - #### iOS:
        - Provenance:
            - ![xcode-snippet-onSwitch]&nbsp; App Groups
                - 🔲 ~~`group.provenance-emu.provenance`~~
                - ☑️ `group.[change-this].provenance`
            - ![xcode-snippet-onSwitch]&nbsp; iCloud
            - ![xcode-snippet-onSwitch]&nbsp; Multipath
            - ![xcode-snippet-onSwitch]&nbsp; Push Notifications
            - ![xcode-snippet-onSwitch]&nbsp; Siri<br><br>
        - Spotlight:
           - ![xcode-snippet-onSwitch]&nbsp; App Groups
           - ![xcode-snippet-onSwitch]&nbsp; iCloud
              - 🔘Specify custom containers:<br>
              &nbsp;&nbsp;&nbsp;&nbsp; 🔲 ~~`iCloud.com.provenance-emu.provenance`~~<br>
              &nbsp;&nbsp;&nbsp;&nbsp; ☑️ `iCloud.com.[change-this].provenance`
    - #### tvOS:
        - ProvenanceTV:
            - ![xcode-snippet-onSwitch]&nbsp; App Groups
                - 🔲 ~~`group.provenance-emu.provenance`~~
                - ☑️ `group.[change-this].provenance`
            - ![xcode-snippet-onSwitch]&nbsp; iCloud
            - ![xcode-snippet-onSwitch]&nbsp; Push Notifications<br><br>
        - TopShelf:
           - ![xcode-snippet-onSwitch]&nbsp; App Groups
                - 🔲 ~~`group.provenance-emu.provenance`~~
                - ☑️ `group.[change-this].provenance`

    ![xcode-build-settings-capabilities-appgroups-gif]<br>
    <sup>⚠️&nbsp; .gif outdated, refer to text instructions.</sub><br>
3. Define the value for `PVAppGroupId` in `PVAppConstants.swift` with your App Group ID.<br>
    ![xcode-appconstants]
4. Hit the `▶︎` (Run) button to build to your device.
5. Provenance will compile and run on your device. Unless testing, hit `◼︎` (Stop). Done

<br>Updating
------------
When there is a new release or recent commits to a source branch you have a few options for updating. You can *side-load* a prebuild over your existing side-loaded installation or you can *pull* the local source and build over your existing built-from-source installation. ***New:*** Update & Build via `make` (untested).

#### Update Options
- [⤵️](#re-sideload)&nbsp; [**Sideload**](#side-loading) (releases *only*)
- [🔃](#pull)&nbsp; [**Pull**](#pull) latest changes using…
  - [![terminal-21x17]](#terminal)&nbsp; [Terminal](#update-with-terminal)
  - [![tower-21x17]](#tower)&nbsp; [Tower](#update-with-tower)
- [⏩](#update-and-build)&nbsp; [**Update & Build**](#update-and-build)

<!---
  - [![github-destkop-21x17]](#github-desktop)&nbsp; ~GitHub Desktop~
  - [![xcode-21x14]](#xcode)&nbsp; ~Xcode~
--->

#

### Pull

#### Update with Terminal¹
1. Navigate to the 'Provenance' directory with: `cd [path]`<br>
   <sup>(can drag & drop a folder on Terminal after `cd` to get directory path)</sup><br> 
2. Update latest source *(Options)*:
    - Overwrite Changes: If you haven't yet made *any* changes to source files or don't mind overwriting them and reapplying your Bundle IDs, App Groups from the original installation:
        ```sh
        git pull origin develop
        ```
    - Stash Changes: If want to reapply your changes to source files (especially any PRs you are working on or simply your Bundle IDs App Groups), you will need to stash and re-apply them with:
        ```sh
        git stash
        git reset --hard HEAD
        git pull origin develop
        git stash pop
        ```
4. Update submodules and frameworks
    ```sh
    make update
    make open
    ```
6. Return to Xcode and…
    - Return to [Build: Step 3](#build-3) to reapply your settings, else…
    - If stashed changes above, just hit the `▶︎` (Run) button.
7. Provenance will compile and run on your device. Unless testing, hit `◼︎` (Stop). _Done._

<sub>¹ The Terminal app can be found in: */Applications/Utilities*</sub><br>

#

<!---

#### Update with GitHub Desktop
Coming…

#

#### Update with Xcode
Coming…

#
--->

#### Update with Tower
1. In `Repositories` double-click `Provenance` or select and click `Open`
2. With 'develop' branch marked (HEAD), click `Fetch`
3. If develop branch shows a number next to it, click `Pull`
4. Click `Stash Changes`
5. After changes are pulled, click `Apply Stash`, select stash and click `Apply Stash` 
6. In Terminal:
    ```sh
    cd [path to Provenance]
    make update
    make open
    ```
6. Return to Xcode: Hit the `▶︎` (Run) button.
7. Provenance will compile and run on your device. Unless testing, hit `◼︎` (Stop). _Done._

<sub>To learn more about stashing refer to Tower's [Using the Stash](https://www.git-tower.com/help/mac/working-copy/stash) documentation.</sub><br>

#

### <a id="update-and-build"></a>Update & Build

If you've already done the First-time Setup, then you can build from the command-line using the following commands. These commands will pull any updates and build, so you can opt to update and build using only the terminal in the future.

- #### iOS (iPhone, iPad):

    ```sh
    make ios
    ```

- #### tvOS (Apple TV):

    ```sh
    make tvos
    ```
#

<br>

<sub>⁉️&nbsp; If all else fails, delete Provenance folder and [start over](#get-source).</sub><br>

----
<br>

## <a id="troubleshooting-alt"></a>💢&nbsp; Troubleshooting:
If you are having trouble building or side-loading the app, check for your issue here or below in [Known Issues](#known-issues-alt).

### Unable to code-sign / install…
- Change the Bundle IDs of the app targets and extensions, as described in [Build Source](#build-source) steps.
- If you are using a free Apple developer account, you can only install a total of 3 apps per Apple ID at a time. You must use delete some apps you are signing, or install with different Apple ID and Bundle IDs.
- If you used to have a free Safari Developer Account which is no longer supported by Apple, you have two options: 
  1) Upgrade to a _<u>paid</u>_ [Apple Developer][apple-developer-program] account. 
  2) Use a different Apple ID that _<u>is not</u>_ an expired and deprecated Safari Developer account.
 
### Can't install after changing fork / pulling…
1. Check the Bundle IDs haven't been reset to the projects defaults.
2. If not, select your team drop down and reselect your team / name. Sometimes Xcode gets out of sync with the identity being used after a merge / pull / branch change, especially in the extension targets.

#### `Cycle in dependencies between targets…` error
- Circular dependency error. Clean Build Folder (⇧⌘K) and/or nuke Xcode's derived data: `rm -rf ~/Library/Developer/Xcode/DerivedData` and restart Xcode.

### Stuttering sound or lag
- This probably means you built the _debug version_ by mistake (app will be named `Prov Debug` on Home Screen and the version displayed in Settings will be `DEBUG`)… If so, Re-build using `Provenance-Release` (iOS) or `ProvenanceTV-Release` (tvOS) option in Xcode.

### Side-loading cannot authenticate
- If using 2-Factor Authentication, you will need to go to [Apple ID][apple-id] settings and make a key and save it for use in Cydia Impactor, type it verbatim.

#### `—application-identifier entitlement does not match…`
- This means you need to match the Bundle IDs with the ones from your previous side-load or build on your device. If you don't know it, or used a 3rd party web-sign (unsupported), we recommend you [backup your files][restoring-files], delete the app and try to [clean-install](#installation-options).

#### `Your maximum App ID limit has been reached…`
- You have made too many Bundle IDs (App IDs) in one week on a free Apple developer account. Stop making new Bundle IDs and revert to one you already made. You are chasing the wrong problem. If all else fails, use a different Apple ID, and make only one new, unique Bundle ID with it (and save it for later when you need to re-sign in 7 days).

#### `something something …Mupen` build error
- You are missing submodules. **Do not** download .zip from GitHub. Use Terminal. Go back to [Get Source](#get-source) and **do not** skip any steps. 

### Unsupported arch
- You are probably trying to build for a 32-bit device. Provenance only support 64bit devices at this time.  as only mupen64plus requires 64-bit at this time, try this as a **workaround**: Remove the mupen64plus framework from the apps `Embed` and `Link` stages and from the `Build → Targets` list in the `Edit Scheme…` settings.

### Duplicate app
- If app installs or updates as a duplicate app instead of updating existing installation, you need delete it and  use the _same_ Bundle ID as your original build or you'll end up with a double installation…

#### `Linking…carthage/…Error: Permission denied @ dir_s_mkdir - /usr/local/Frameworks…`
- Just a permissions error with the directory, it can be fixed with:<br>
    ```sh
    sudo mkdir /usr/local/Frameworks
    sudo chown $(whoami):admin /usr/local/Frameworks
    brew link carthage
    ```
#### `Linking… Failed`
 - Fails when switching from one target to another. Try…
    1. Delete `Build` folders in `Provenance/Carthage/` and `/Provenance/PVSupport/Carthage/`
    2. In Xcode: Run `Clean` a/o `Clean Build Folder` and rebuild.

#### `bundler: failed to load command…` error
 - Carthage might have a dirty cache, clean with `rm -rf ~/Library/Caches/org.carthage.CarthageKit`

#### `git@github.com: Permission denied (publickey)…`
 - Setup an [SSH Key on your GitHub account](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/), or…
 - Add the following to your bash file via `nano ~/.gitconfig` (save with Write Out `^O`):
    ```sh
    [url "https://github.com"]
    insteadOf = ssh://git@github.com
    ```

#### `conflicting provisioning settings…Distribution`
 - In Build Settings for the targets with errors, manually reset all the Code Signing Identities that are `iOS Distribution` to be `iPhone Developer`, and try building again.

<br>

## <a id="known-issues-alt"></a>⚠️&nbsp; Known Issues:

#### `something about database` build error
- This means there have been changes to the database model which is no longer compatible with your previous build. In order to update you ***must*** clean install (delete app and re-install, not build or install over over existing app). If you would like to migrate your save games and states, you can refer to [Restoring Files][restoring-files].<br>
<sub>🏍&nbsp; You can install "sidecar" for testing by using a different bundle ID than your previous/main install.</sub><br>

---

🗯 If you are still stuck ask for [help][discord-help] on our Discord.

<!--- Ref Icons ---------------->
[github-destkop-21x17]: https://user-images.githubusercontent.com/3118097/37563567-dbbdcc18-2a40-11e8-9746-aebb621cc4c5.png
[github-favicon-21x17]: https://user-images.githubusercontent.com/3118097/37563579-3d844ff8-2a41-11e8-8356-ec51965dee98.png
[terminal-21x17]: https://user-images.githubusercontent.com/3118097/37563629-48ec3f26-2a42-11e8-9fd8-784e9e830ebe.png
[tower-21x17]: https://user-images.githubusercontent.com/3118097/37563630-4903ebbc-2a42-11e8-888a-09a94fc0058d.png
[xcode-21x14]: https://user-images.githubusercontent.com/3118097/37563631-491c9f5e-2a42-11e8-8bdd-b875f7718c18.png
[xcode-project-21x17]: https://user-images.githubusercontent.com/3118097/37574055-3deebf60-2adb-11e8-9de1-9acdee9c5b03.png
[xcode-workspace-21x17]: https://user-images.githubusercontent.com/3118097/37574056-3e07abe2-2adb-11e8-948c-acb4d539e658.png

<!--- Ref Images --------------->
[finder-xcworkspace-file]: https://user-images.githubusercontent.com/3118097/37563995-73fdd65e-2a4a-11e8-949f-5aa8351dcbb2.png
[github-download]: https://user-images.githubusercontent.com/3118097/37564285-dae899e4-2a4f-11e8-8c15-04147d66fb2c.png
[xcode-project-settings]: https://user-images.githubusercontent.com/3118097/37565099-de051fac-2a5f-11e8-8e41-f96dfacf1a9c.png
[xcode-appconstants]: https://user-images.githubusercontent.com/3118097/37565204-feb06084-2a61-11e8-980e-39f10f0d3a05.png
[xcode-snippet-release-iOS]: https://user-images.githubusercontent.com/3118097/41824506-165731fc-77c6-11e8-965d-ac56b65e560c.png
[xcode-snippet-release-tvOS]: https://user-images.githubusercontent.com/3118097/41824642-6fc72e52-77c8-11e8-88ad-7d4a464974ef.png
[xcode-snippet-offSwitch]: https://user-images.githubusercontent.com/3118097/48986708-22f14800-f0cd-11e8-98ec-6f093375d969.png
[xcode-snippet-onSwitch]: https://user-images.githubusercontent.com/3118097/48986709-2389de80-f0cd-11e8-8d98-119792b0bc4f.png
[xcode-snippet-team]: https://user-images.githubusercontent.com/3118097/40101989-0a73fa7e-589e-11e8-8f73-7f99195133a1.png
[get-source-terminal-gif]: https://user-images.githubusercontent.com/3118097/40098973-dc3642e4-5892-11e8-8248-eb7861acea23.gif
[xcode-prefs-sign-in-gif]: https://user-images.githubusercontent.com/3118097/40101778-4dbc3fae-589d-11e8-916a-062202283aa1.gif
[xcode-project-settings-general-gif]: https://user-images.githubusercontent.com/3118097/40105626-5b7e9bc2-58a8-11e8-8c39-3b1d8119979a.gif
[xcode-build-settings-capabilities-appgroups-gif]: https://user-images.githubusercontent.com/3118097/40277312-d8cb585a-5bd1-11e8-8292-29482e3b8fe6.gif
[appleid-2factor-generate]: https://user-images.githubusercontent.com/3118097/41823021-93156632-77ad-11e8-9eee-4d5f74672b94.png