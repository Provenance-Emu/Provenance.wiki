* **Why is the app running slow?**
   * Make sure you have the _Release) profile selected when [building from source.](https://github.com/Provenance-Emu/Provenance/wiki/Installing-Provenance#build-source)
   * On older devices, to speed up N64, change `#define FORCE_RICE_VIDEO 0` to `#define FORCE_RICE_VIDEO 1` in [MupenGameCore.m](https://github.com/Provenance-Emu/Provenance/blob/574f6834573392b57d9b6c5b58d84620844700a8/PVMupen64Plus/MupenGameCore.m#L34)
   * All cores should run full speed on any generation Apple TV, or iPhone 7 or newer.
   * Turn off `Smoothing` and `CRT` effects in the application settings.
   * Devices as old as iPad 2 should run up to 16 bit generation systems at full speed. A complete performance comparison has not been done but this is a general guideline based on user reports and developer testing.