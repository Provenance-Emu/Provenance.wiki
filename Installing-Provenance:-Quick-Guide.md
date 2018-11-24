[installing]: https://github.com/Provenance-Emu/Provenance/wiki/Installing-Provenance
[building]: https://github.com/Provenance-Emu/Provenance/wiki/Installing-Provenance#build-source

<!------------------------------>


| ⚠️ This is the _TLDR;_ version of installing for advanced users. |
|----|

If you're not comfortable with `git` and command-line, follow the [Full Installation Guide][installing].

## New Checkouts
These steps will clone and setup your machine with the required tools (Carthage, Ruby gems…)

```sh
git clone git@github.com:Provenance-Emu/Provenance.git
cd Provenance
make setup
make open
```

> NOTE: Replace the clone step with `git clone https://github.com/Provenance-Emu/Provenance.git` if you haven't setup GitHub SSH Keys. [Instructions](github-ssh)</sup>

## Getting Updates
```sh
make update
make open
```

## Build & Install

Experienced devs with Apple developer accounts and Xcode need only to…


1. Change bundle IDs for Provenance, Provenance TV, Spotlight and TopShelf extensions to your own id's. <sup>Remember that the extensions need to have the same root as their apps. iOS and tvOS can share a bundle ID</sup>
2. Select the `Provenance-Release` or `ProvenanceTV-Release` scheme
3. Build and Run (⌘R)

#

For everyone else new to Xcode and code-signing, follow the full, step-by-step [building instructions][building].
