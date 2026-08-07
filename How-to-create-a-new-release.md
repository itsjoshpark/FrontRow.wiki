This is really for me to remember what I need to do but feel free to read up on it.

Releases are built, signed, notarized, and published by the [🚀 Release](https://github.com/itsjoshpark/FrontRow/actions/workflows/release.yml) workflow. There is nothing to build locally.

### Release
1. Write the release notes to `.sparkle/notes/<version>.html` and merge them to `main`
   1. HTML fragment only, no `<html>`/`<body>` wrapper. See `.sparkle/notes/README.md`
   2. These are what users read in the Sparkle update dialog, so write for users, not a changelog of commits
   3. The version is the one you are about to release — a minor bump from `v2.10` means `2.11.0.html`
2. Actions > 🚀 Release > Run workflow
   1. Choose `patch`, `minor`, or `major`
   2. Leave **dry run** unchecked for a real release
3. That's it. The workflow tags, publishes the GitHub release, and updates the appcast

### What the workflow does
- **Marketing version**: latest tag + the chosen bump (`v2.10` + minor → `2.11.0`)
- **Build number**: the commit count, so it always increases and is never typed by hand
- **Signs and notarizes**, then staples the ticket to the dmg
- **Tags and releases** only after notarization succeeds — a failed run leaves no tag, no release, and no appcast change, so just run it again
- **Appends to `appcast.xml`** and commits it to `main`, which is what makes the update live (`SUFeedURL` points at `raw/main/.sparkle/appcast.xml`)

### Before the first run
Add these repository secrets (Settings > Secrets and variables > Actions):

| Secret | Where it comes from |
| --- | --- |
| `DEVELOPER_ID_CERT_P12_BASE64` | Keychain Access, export the Developer ID Application cert as `.p12`, then `base64 -i cert.p12 \| pbcopy` |
| `DEVELOPER_ID_CERT_PASSWORD` | The password set during that export |
| `AC_API_KEY_P8_BASE64` | App Store Connect > Users and Access > Integrations > Team Keys, then `base64 -i AuthKey_XXX.p8 \| pbcopy` |
| `AC_API_KEY_ID` | Shown next to the key |
| `AC_API_ISSUER_ID` | Shown above the key list |
| `SPARKLE_ED_PRIVATE_KEY` | `generate_keys -x key.txt`, then copy the file contents. Find `generate_keys` by secondary clicking the Sparkle dependency in Xcode, Show in Finder, then one directory up into `bin` |

Do a **dry run** first — it builds, signs, and notarizes, then stops before tagging and uploads the dmg as a workflow artifact.

### Version numbering
Versions are three-part from 2.11.0 onward (older tags like `v2.10` were two-part). The build number moved to the commit count, so it jumps from 24 to ~206 on the first automated release. That is fine: Sparkle only requires it to increase, and it can never be lowered again without stranding everyone on the previous version.

### If something goes wrong
- **Before notarization**: nothing was published, re-run the workflow
- **After the release is published but the appcast step failed**: the release exists but no one is offered it. Re-running would try to reuse the tag, so either delete the tag and release and re-run, or add the appcast entry by hand with `scripts/append-appcast-item.sh`
- **Wrong release notes**: edit `.sparkle/notes/<version>.html`, then edit the matching `<description>` in `appcast.xml` — the notes are copied in, not linked

### Building locally
Local builds have `CURRENT_PROJECT_VERSION = 0` on purpose. If you archive locally by accident, the build number is below every released version, so Sparkle will never offer it — a dud rather than a broken update feed. Release through the workflow.
