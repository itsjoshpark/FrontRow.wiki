This is really for me to remember what I need to do but feel free to read up on it.

Releases are built, signed, notarized, and published by the [🚀 Release](https://github.com/itsjoshpark/FrontRow/actions/workflows/release.yml) workflow. There is nothing to build locally.

### Release
1. Write the release notes to `.sparkle/notes/<version>.html` and merge them to `main`
   1. HTML fragment only, no `<html>`/`<body>` wrapper. See `.sparkle/notes/README.md`
   2. These are what users read in the Sparkle update dialog, so write for users, not a changelog of commits
   3. Name it for the version you are about to release — a minor bump from `2.10` means `2.11.0.html`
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

### Before the first run
Add these repository secrets (Settings > Secrets and variables > Actions):

| Secret | Where it comes from |
| --- | --- |
| `AC_API_KEY_P8_BASE64` | App Store Connect > Users and Access > Integrations > Team Keys. Downloadable **once**, so `base64 -i AuthKey_XXX.p8 \| pbcopy` straight away |
| `AC_API_KEY_ID` | The `XXX` in the key's filename, also shown next to the key |
| `AC_API_ISSUER_ID` | The UUID above the key list. Per-team, so the same for every key |
| `SPARKLE_ED_PRIVATE_KEY` | `generate_keys -x key.txt`, then copy the file contents. Find `generate_keys` by secondary clicking the Sparkle dependency in Xcode, Show in Finder, then one directory up into `bin` |

There is **no signing certificate secret**. Signing is cloud-managed: Apple holds the Developer ID private key and `xcodebuild` fetches it using the API key. Nothing to export, nothing to renew.

Do a **dry run** first — it builds, signs, and notarizes, then stops before tagging and uploads the dmg as a workflow artifact.

### Credentials and expiry
- **App Store Connect API key** — does not expire. Valid until revoked
- **Sparkle EdDSA key** — does not expire. Only matters if it is lost, since the public key is baked into every shipped app
- **Developer ID certificate** — lasts 5 years, currently expiring **1 February 2027**. Apple manages it, but if it lapses (or the Developer Program membership does) signing stops working. The workflow warns 30 days out and fails outright once expired
- Already-released builds are unaffected by certificate expiry — they carry a secure timestamp, which outlives the certificate

### Version numbering
Marketing versions are three-part from 2.11.0 onward (older tags like `v2.10` were two-part). `MARKETING_VERSION` in `project.pbxproj` is the source of truth — the workflow reads it, bumps it, and writes the result back.

The build number is the commit count, so it jumps from 24 to ~206 on the first automated release. That is fine: Sparkle only requires it to increase, and it can never be lowered again without stranding everyone on the previous version. It is never read back as input, only recorded.

### Building locally
`project.pbxproj` holds the last released version, so a local build reports the same version as the current release and Sparkle will not offer to update it. Release through the workflow — an accidental local archive would carry a build number equal to the released one, which Sparkle never treats as newer.

### If something goes wrong
- **Preflight fails** — the API key was rejected. Check the three `AC_*` secrets and that the key has not been revoked
- **Archive fails to find a signing certificate** — the API key's role is the first thing to suspect; cloud signing needs certificate-management rights (Admin)
- **Anything before notarization** — nothing was published, just re-run
- **Published but the appcast step failed** — the release exists but no one is offered it. Re-running would try to reuse the tag, so either delete the tag and release and re-run, or add the appcast entry by hand with `scripts/append-appcast-item.sh`
- **Wrong release notes** — edit `.sparkle/notes/<version>.html`, then edit the matching `<description>` in `appcast.xml`. The notes are copied in, not linked
