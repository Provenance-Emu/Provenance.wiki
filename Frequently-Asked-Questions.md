* **Why is the app running slow?**
   * Make sure you have the _Release) profile selected when [building from source.](https://github.com/Provenance-Emu/Provenance/wiki/Installing-Provenance#build-source)
   * On older devices, to speed up N64, change `#define FORCE_RICE_VIDEO 0` to `#define FORCE_RICE_VIDEO 1` in [MupenGameCore.m](https://github.com/Provenance-Emu/Provenance/blob/574f6834573392b57d9b6c5b58d84620844700a8/PVMupen64Plus/MupenGameCore.m#L34)
   * All cores should run full speed on any generation Apple TV, or iPhone 7 or newer.
   * Turn off `Smoothing` and `CRT` effects in the application settings.
   * Devices as old as iPad 2 should run up to 16 bit generation systems at full speed. A complete performance comparison has not been done but this is a general guideline based on user reports and developer testing.
* **What does the CRT filter do?**
   * The CRT filter emulates the the look of an old TV that many of these systems were originally designed on. It adds tube warp (curved screens of the old days), scan line and pixel bleeding effects. Many old games were designed with the fact that old TVs weren't very sharp and would bleed color and brightness between 'pixels'. This effect is supposed to make the games look closer to how they would appear on the TVs they were designed to be played on.
   * This effect **is not recommended for handheld systems** since they used flat LCD screens that didn't look like a Tube CRT TV. An LCD effect has not been added yet but is planned.
   * ***This effect can slow down older devices. Disable if games run slow***
   * **Off** <br><a href="https://provenance-emu.com/github-files/wiki-images/CRTOff.jpg" target="_blank"><img src="https://provenance-emu.com/github-files/wiki-images/CRTOff.jpg" width="40%" height="40%" alt="CRT Off Preview"></a>
   * **On** <br><a href="https://provenance-emu.com/github-files/wiki-images/CRTOn.jpg" target="_blank"><img src="https://provenance-emu.com/github-files/wiki-images/CRTOn.jpg" width="40%" height="40%" alt="CRT On Preview"></a>