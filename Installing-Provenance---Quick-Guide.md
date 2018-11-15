
**⚠️ This is the _tldr;_ version of installing. If you're not comfortable with `git` and the command line, follow the full installation guide [here]()**

## New checkouts
These steps will clone and setup your machine with the required tools (Carthage, ruby gems)

<sup>Replace the clone step with `git clone https://github.com/Provenance-Emu/Provenance.git` if you haven't setup GitHub SSH Keys. [Instructions](github-ssh)</sup>

```sh
git clone git@github.com:Provenance-Emu/Provenance.git
cd Provenance
make setup
make open
```

## Getting updates
```sh
make update
make open
```

## Build & Install

Experienced devs with developer accounts and XCode only need to,


1. Change bundle id's for Provenance, Provenance TV, Spotlight and TopShelf extensions to your own id's. <sup>Remember that the extensions need to have the same root as their apps. iOS and tvOS can share a bundle id</sup>
2. Select the _Provenance-Release_ or _ProvenaceTV-Relese_ scheme
3. Build and Run (command + r)

For everyone else new to Xcode and code signing, follow [building instructions](https://github.com/Provenance-Emu/Provenance/wiki/Installing-Provenance#build-source).
