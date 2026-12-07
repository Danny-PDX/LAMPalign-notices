# LAMPalign-notices

Notice of updates for LAMPalign.

LAMPalign reads `latest.json` from this repository when it starts. If the version there is higher than the one installed, it tells the user an update is available and offers to open the download page. Nothing about the user or their computer is sent.

## Announcing a new version

Edit `latest.json` on the `main` branch:

| Field | What to put |
|---|---|
| `version` | The new version number, for example `3.0.13` |
| `released` | The date, as `2026-12-07` |
| `download` | The link people open to get the installer (must start with `https://`) |
| `notes` | Optional, one short line shown with the notice. This file is public, so keep it general. |

The change reaches users the next time they start LAMPalign. GitHub can take about five minutes to serve an edited file.
