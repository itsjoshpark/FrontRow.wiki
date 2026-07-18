This is really for me to remember what I need to do but feel free to read up on it.

### Build & Notarize
1. Create Archive from Xcode
   1. Product > Archive
   2. Distribute App > Direct Distribution
   3. After app is code signed & notarized, export app
2. Create dmg: `create-dmg --no-code-sign "./Front Row.app"`
   1. Rename `Front Row.dmg` if needed
3. Notarize dmg: `xcrun notarytool submit "./Front Row.dmg" --keychain-profile notarytool-password --wait`
4. Staple ticket: `xcrun stapler staple "./Front Row.dmg"`

### Publish Update
1. Create release on GitHub
2. Retrieve release `published_at` date from [here](https://api.github.com/repos/itsjoshpark/FrontRow/releases)
3. Cryptographically sign update: `../artifacts/sparkle/Sparkle/bin/sign_update "./Front Row.dmg"`
   1. `./artifacts/sparkle/Sparkle/bin/sign_update` can be found by secondary clicking the Sparkle dependency in Xcode, selecting Show in Finder, then going one directory up
4. Update `appcast.xml` with date and signature info