Provenance currently does not (yet) support Xcode 10.2 / Swift 5.

You'll need to stick with Xcode 10.1 to compile from source.
You can install multiple versions of Xcode side by side though, following these steps.

1. Download 10.1 from here: https://developer.apple.com/download/more/
2. Extract
3. Rename extracted app XCode10.1
4. Move app to /Applicatioxx
5. Open it (if prompted to install additional tools, select yes)
6. Once open goto XCode Preferences -> Locations -> Command line tools: Choose Xcode 10.1

![](https://cdn.discordapp.com/attachments/426555484221341708/567147803369799680/Screen_Shot_2019-04-14_at_8.41.49_PM.png)

You can also change the active version for command line compiling with `xcode-select`.
```sh
sudo xcode-select -s /Applications/Xcode\ 10.1.app/Contents/Developer
```