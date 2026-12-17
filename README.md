# george-bridge-updates
George Bridge macOS update downloads and signed Sparkle appcast

## macOS manual download

Every macOS download linked from the public website must unpack to exactly `George Bridge.app` (plus optional `__MACOSX` metadata), never `George Bridge 2.app`. For compatibility with older updater parsers, keep the already signed Sparkle archive and appcast unchanged. Build the public manual ZIP from the verified signed bundle, with canonical basename, using `ditto -c -k --sequesterRsrc --keepParent`. Extract into an empty directory and verify the exact bundle name and `codesign --verify --deep --strict`. Upload as `George-Bridge-<version>-macOS-universal.zip`, verify the GitHub asset digest and point the website button at this artifact. Do not silently overwrite the signed update archive.
