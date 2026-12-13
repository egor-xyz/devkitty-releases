# Devkitty releases

This repository hosts public application downloads and the signed Sparkle update
feed for Devkitty. It does not contain the application source code.

**Platform:** macOS 27 or newer, Apple Silicon.
**Bundle ID:** `app.devkitty.terminal` (team `74HV266F6J`).

## Download

**Current build:** [Download the latest Devkitty](https://github.com/egor-xyz/devkitty-releases/releases/latest)

This link always opens the newest Developer ID signed and Apple notarized build. Download the
`DevKitty-1.0.0-<build>.zip` asset, unzip it, and move `Devkitty.app` to Applications.
Website: https://devkitty.app

### Homebrew

```sh
brew install --cask egor-xyz/tap/devkitty
```

The cask lives in [egor-xyz/homebrew-tap](https://github.com/egor-xyz/homebrew-tap) and installs the same
signed and notarized app. Already installed Devkitty from the ZIP? Add `--adopt` to let Homebrew manage it:
`brew install --cask --adopt egor-xyz/tap/devkitty`. Settings stay the same either way.

Older builds are replaced by newer ones. If you were given a link to an older build,
use the link above.

## In-app updates

Devkitty updates itself from this HTTPS feed, whether it was installed from the ZIP or with Homebrew:

https://raw.githubusercontent.com/egor-xyz/devkitty-releases/main/appcast.xml

The app verifies Ed25519 signatures on the feed and update packages. Release
packages are also Developer ID signed and notarized. The private update key
is never published here.
