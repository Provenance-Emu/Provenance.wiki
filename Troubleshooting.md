Provenance is a small team of volunteers. If you're having issues with the app, the best help you'll get is your own debugging.

Provenance has an assortment of ways to help self debug.

First check the [F.A.Q.](https://github.com/Provenance-Emu/Provenance/wiki/Frequently-Asked-Questions) to see if your problem has already been explained.

## Viewing Log Data

Provenance uses [CocoaLumberjack](https://github.com/CocoaLumberjack/CocoaLumberjack) to collect and send log data to various locations. One of which is the Open Source log viewer application, [NSLogger](https://github.com/fpillet/NSLogger/).

NSLogger runs on both OS X and iOS devices and can be used to see log data from Provence in real time provided both the viewer and device running Provenance are reachable on the same network via Bonjour.

You can download the latest releases of NSLogger.app [here](https://github.com/fpillet/NSLogger/releases)