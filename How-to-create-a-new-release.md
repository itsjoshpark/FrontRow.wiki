Releases are built, signed, notarized, and published by the [🚀 Release](https://github.com/itsjoshpark/FrontRow/actions/workflows/release.yml) workflow. There is nothing to build locally.

### Release
1. Write the release notes in `.sparkle/notes/next.md` and merge them to `main`
   1. No version in the name — nothing to decide yet. The workflow renames it afterwards
   2. Markdown, as `- Added: …` bullets. No HTML tags and no code blocks — both are rejected. See `.sparkle/notes/README.md`
   3. The file is the GitHub release body verbatim, and is converted to HTML for the Sparkle update dialog, so write for users, not a changelog of commits
2. Actions > 🚀 Release > Run workflow
   1. Choose `patch`, `minor`, or `major`
   2. Leave **dry run** unchecked for a real release
3. That's it. The workflow tags, publishes the GitHub release, and updates the appcast

### What the workflow does
- **Marketing version**: read from `project.pbxproj` + the chosen bump (`2.10` + minor → `2.11.0`)
- **Build number**: the commit count, so it always increases and is never typed by hand
- **Records both** back into `project.pbxproj` in the same commit as the appcast, so a local build always reports the last released version
- **Signs and notarizes**, then staples the ticket to the dmg
- **Tags and releases** only after notarization succeeds — a failed run leaves no tag, no release, and no appcast change, so just run it again
- **Appends to `appcast.xml`** and commits it to `main`, which is what makes the update live (`SUFeedURL` points at `raw/main/.sparkle/appcast.xml`)
- **Renders the notes** with `cmark-gfm`, GitHub's own Markdown implementation, so the appcast's HTML reads the same as the release page
- **Archives the notes** as `.sparkle/notes/<version>.md` and leaves a fresh `next.md` ready for the following release

Use **dry run** to build, sign, and notarize without publishing anything. The dmg is uploaded as a workflow artifact so it can be checked before committing to a real release.

### Before the first run
Add these repository secrets (Settings > Secrets and variables > Actions):

| Secret | Where it comes from |
| --- | --- |
| `DEVELOPER_ID_CERT_P12_BASE64` | Keychain Access, export the **Developer ID Application** identity — the certificate *with its private key beneath it*, not the certificate alone — as `.p12`, then `base64 -i cert.p12 \| pbcopy` |
| `DEVELOPER_ID_CERT_PASSWORD` | The password set during that export |
| `AC_API_KEY_P8_BASE64` | App Store Connect > Users and Access > Integrations > Team Keys. Downloadable **once**, so `base64 -i AuthKey_XXX.p8 \| pbcopy` straight away |
| `AC_API_KEY_ID` | The `XXX` in the key's filename, also shown next to the key |
| `AC_API_ISSUER_ID` | The UUID above the key list. Per-team, so the same for every key |
| `SPARKLE_ED_PRIVATE_KEY` | `generate_keys -x key.txt`, then copy the file contents. Find `generate_keys` by secondary clicking the Sparkle dependency in Xcode, Show in Finder, then one directory up into `bin` |

If there is no Developer ID Application certificate in Keychain Access, create one in Xcode: Settings > Accounts > Manage Certificates > **+** > Developer ID Application. This generates the private key locally, which is what makes it exportable.

### Credentials and expiry

| Credential | Expires? | What to do |
| --- | --- | --- |
| **Developer ID certificate** | **Yes** — 5 years. Currently **1 February 2027** | Xcode > Settings > Accounts > Manage Certificates > **+** > Developer ID Application. Export the new identity as `.p12` and update `DEVELOPER_ID_CERT_P12_BASE64` and `DEVELOPER_ID_CERT_PASSWORD` |
| **App Store Connect API key** | No — valid until revoked | Nothing. If it is ever revoked, create a new Team Key and update `AC_API_KEY_P8_BASE64`, `AC_API_KEY_ID`, and `AC_API_ISSUER_ID` |
| **Sparkle EdDSA key** | No | Nothing, and do not regenerate it. The public key is baked into every shipped app, so a new key means existing users stop accepting updates |

Notes on the certificate, the only one that expires:

- The workflow warns 30 days out and fails outright once expired, so it will not surprise you mid-release
- A lapsed Apple Developer Program membership invalidates it well before the 5-year date
- Already-released builds are unaffected — they carry a secure timestamp, which outlives the certificate
- It is imported into a temporary keychain on the runner. Signing assets are never provisioned on demand, so no certificates accumulate in the account

### Version numbering
Marketing versions are three-part from 2.11.0 onward (older tags like `v2.10` were two-part). `MARKETING_VERSION` in `project.pbxproj` is the source of truth — the workflow reads it, bumps it, and writes the result back.

The build number is the commit count, so it jumps from 24 to ~210 on the first automated release. That is fine: Sparkle only requires it to increase, and it can never be lowered again without stranding everyone on the previous version. It is never read back as input, only recorded.

### Building locally
`project.pbxproj` holds the last released version, so a local build reports the same version as the current release and Sparkle will not offer to update it. Release through the workflow — an accidental local archive would carry a build number equal to the released one, which Sparkle never treats as newer.

### Checking a dry-run build
```sh
gh run download <run-id> -n FrontRow_v<version>.dmg
xcrun stapler validate FrontRow_v<version>.dmg
hdiutil attach FrontRow_v<version>.dmg
spctl -a -vvv -t install "/Volumes/Front Row <version>/Front Row.app"
```

### If something goes wrong
- **Preflight fails on the certificate** — usually a `.p12` exported without its private key. Expand the certificate row in Keychain Access and export the identity, not just the certificate
- **Preflight fails on the API key** — check the three `AC_*` secrets and that the key has not been revoked
- **Anything before notarization** — nothing was published, just re-run
- **Published but the appcast step failed** — the release exists but no one is offered it. Re-running would try to reuse the tag, so either delete the tag and release and re-run, or add the appcast entry by hand with `scripts/append-appcast-item.sh`
- **Release notes wrong, before releasing** — just edit `.sparkle/notes/next.md`
- **Release notes wrong, after releasing** — edit the archived `.sparkle/notes/<version>.md`, then `gh release edit v<version> --notes-file` it, then edit the matching `<description>` in `appcast.xml`, which holds the HTML from `scripts/render-notes.sh`. The notes are copied in, not linked
- **"next.md is still the unedited template"** — the notes were never written. Fill in `.sparkle/notes/next.md` and re-run
- **"next.md contains HTML tags"** or **"rendered a code block"** — the notes are Markdown now. Use `- item`, and do not indent lines four spaces
