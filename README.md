# george-bridge-updates
George Bridge macOS update downloads and signed Sparkle appcast

## macOS manual download

Every macOS download linked from the public website must unpack to exactly `George Bridge.app` (plus optional `__MACOSX` metadata), never `George Bridge 2.app`. For compatibility with older updater parsers, keep the already signed Sparkle archive and appcast unchanged. Build the public manual ZIP from the verified signed bundle, with canonical basename, using `ditto -c -k --sequesterRsrc --keepParent`. Extract into an empty directory and verify the exact bundle name and `codesign --verify --deep --strict`. Upload as `George-Bridge-<version>-macOS-universal.zip`, verify the GitHub asset digest and point the website button at this artifact. Do not silently overwrite the signed update archive.

## Public macOS installer (DMG)

The website and setup guide use the verified drag-to-install DMG. Keep signed Sparkle ZIPs and appcasts unchanged for automatic updates. Build locally on macOS from the existing signed bundle with the canonical name, using the source repository ci/bridge-macos/dmg-background.py and dmg-settings.py (dmgbuild 1.6.7 and Pillow 11.3.0). Before publishing, verify hdiutil, mount read-only, check the Applications symlink, code signature, binary identity, universal architectures and .DS_Store icon positions; verify the uploaded asset digest. Update both website links only after successful verification. The canonical manual ZIP is a fallback, not the primary website download. No GitHub Actions required.
