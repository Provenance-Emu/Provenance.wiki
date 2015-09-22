#####Building Provenance is easy. Everything is included, no need to download external dependencies or submodules, etc.

Requirements
------------

- Xcode 7+
- iOS 9 SDK / tvOS SDK

Building for iOS
----------------

- Download and install Xcode 7 from the Mac App Store (or from the Apple Developer portal).
- Open the Provenance Xcode workspace
- From the project settings, select your Development Team (you may need to create one or have Xcode create it for you).
- Select 'Provenance-Release' from the Scheme menu
- Select your connected iOS device from the device menu
- Hit the Run button.
- Provenance will compile and run on your iOS device.
- Close Provenance and unplug your device, you're done. Enjoy!

Building for tvOS
-----------------

- Same as above, except choose the "ProvenanceTV-Release" target and select your Apple TV from the devices list.

Selecting the `-Release` schemes ensures that Provenance is built with the required optimisations to make it nice and snappy when playing your favourite games.