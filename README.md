# george-bridge-updates
George Bridge macOS update downloads and signed Sparkle appcast.

## Public macOS installer (DMG)

The website and setup guide use the verified drag-to-install DMG. The signed
Sparkle ZIPs and appcasts remain unchanged for automatic updates. The public
DMG must contain exactly George Bridge.app (never George Bridge 2.app) and
the Applications symlink, with the verified Finder layout.

Use the [local v2 release process](https://github.com/chillnbeer/george-bridge/blob/main/ci/bridge-macos/LOCAL-RELEASE.md)
in the source repository. The iMac signing script now requires the local
DMG build and verification receipt before staging a release. After the
existing signed v2 feed has been published, publish-local-dmg.py verifies
the matching ZIP and DMG digests, uploads a missing DMG and atomically
updates both website pages. Existing different assets and downgrades are
rejected. No GitHub Actions or signing-key changes required.

A canonical manual ZIP is an optional fallback, not the public website's
primary download. Do not silently overwrite a signed update ZIP.
