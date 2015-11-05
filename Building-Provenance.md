#####Building Provenance is easy. Everything is included, no need to download external dependencies or submodules, etc.

Requirements
============

- Xcode 7+
- iOS 9 SDK / tvOS SDK
- [Free Apple Developer Account](http://developer.apple.com)

Building Provenance
===================

Getting the Source
------------------

You should always checkout the latest source code from git so that you benefit from the latest bug fixes and features. You can download from the releases page if you don't want to or can't use Git for whatever reason, but just know that those releases will likely be out of date.

- Open Terminal and type `git clone https://github.com/jasarien/Provenance.git`

Compiling for iOS
-----------------

- Open the Provenance Xcode workspace (the white icon, not the blue icon). ![workspace](http://d.pr/i/1a1kH+)
- Open Xcode preferences, and from the Accounts tab, sign in with your developer account.
- From the project settings, select your Development Team and update the bundle ID to something unique. ![team](http://d.pr/i/1bhdg+)
- Select 'Provenance-Release' from the Scheme menu
- Select your connected iOS device from the device menu
- Hit the Run button.
- You might see a message saying there are no signing identities found. Just press "Fix it" and rebuild.
- Provenance will compile and run on your iOS device.
- Close Provenance and unplug your device, you're done. Enjoy!

Building for tvOS
-----------------

- Follow the steps above, except choose the "ProvenanceTV-Release" target and select your Apple TV from the devices list.

Optimisations
-------------

Selecting the `-Release` schemes ensures that Provenance is built with the required optimisations to make it nice and snappy when playing your favourite games. If you build with the non `-Release` scheme then Provenance will be laggy, stuttery and have bad audio.