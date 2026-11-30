<p align="center">
  <img src="icon.png" width="128" alt="LinkedWin icon">
</p>

<h1 align="center">LinkedWin</h1>

<p align="center">A jailbreak tweak that automatically plays LinkedIn's Zip, Tango, Queens, Mini Sudoku, Patches, Wend, Crossclimb and Pinpoint games when you open them.</p>

<p align="center">
  <a href="https://github.com/liamschwie/LinkedWin/releases"><img src="https://img.shields.io/github/v/release/liamschwie/LinkedWin?include_prereleases&label=release&color=7c3aed" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/iOS-17.0%2B-7c3aed" alt="iOS 17.0+">
  <img src="https://img.shields.io/badge/jailbreak-rootful%20%7C%20rootless%20%7C%20roothide-7c3aed" alt="Rootful, rootless and RootHide">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPLv3-7c3aed" alt="GPLv3"></a>
</p>

## How It Works

Open a supported game to play automatically. Leave the game or background LinkedIn to cancel.

Each player waits at least 3.25 seconds from its first input before finishing, without changing the game's timer. This is a provisional workaround for fast-save failures; a server minimum has not been confirmed.

## Compatible Versions

**Beta4:** Crossclimb selects rows through input-focus events and uses mobile pick/drop controls for reordering. Patches accepts number-only and shape-only clues. Both adapters completed a daily puzzle in phone testing. Mini Sudoku and Wend still need phone testing with the timing guard; unfinished Queens and partial Zip remain unverified.

## Installation

### From a .deb (Releases)

1. Download the package for your jailbreak from [Releases](https://github.com/liamschwie/LinkedWin/releases):

   | Jailbreak | Package ends in |
   | --- | --- |
   | Rootless (Dopamine, palera1n) | `_iphoneos-arm64.deb` |
   | RootHide (Dopamine RootHide, Relaxin) | `_iphoneos-arm64e.deb` |
   | Rootful (unc0ver, checkra1n, palera1n rootful) | `_iphoneos-arm.deb` |

2. Install it with Sileo, Zebra, or Filza.
3. Fully close and reopen LinkedIn.

Remove the old LinkedIn Games test package and stop Frida player sessions first. Tweak injection must be enabled for LinkedIn.

### Building from source

Requires [Theos](https://theos.dev/docs/installation). RootHide packages also need [RootHide Theos](https://github.com/roothide/theos).

```bash
git clone https://github.com/liamschwie/LinkedWin.git
cd LinkedWin
make package FINALPACKAGE=1    # rootless package in packages/
./scripts/build-release.sh     # rootful, rootless and RootHide packages in packages/
```

Building also needs Node.js, which bundles the game players. Run the tests with `node scripts/test.cjs`.

## Troubleshooting

`frida -U -N com.linkedin.LinkedIn -l frida/read-log.js` prints the tweak's local diagnostic log. It includes save status/errors and elapsed time, with account IDs and credentials redacted.

## Requirements

- Jailbroken iOS 17.0 or later (rootful, rootless, or RootHide)
- A tweak injection platform such as ElleKit, Substitute, or Substrate
- Tweak injection enabled for LinkedIn

## License

This project is made available under the [GNU GPLv3](LICENSE).

<sub>Made by [liamschwie](https://github.com/liamschwie) · [More tweaks](https://github.com/search?q=user%3Aliamschwie+topic%3Ajailbreak-tweak&type=repositories)</sub>
