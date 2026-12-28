# Sharpie Studio · Testing 0.2.6.1

[Official release 0.2.6.0](../README.md#install-in-dalamud) · [Studio guide](../release/README.md) · [Checksums](SHA256SUMS)

This build improves skin detection for vanilla and modded bodies. Sharpie prepares stamps in the background to reduce pauses on large textures. It also filters mouse button flags during placement to help prevent camera movement. Testing and official 0.2.6.0 can sync with each other.

## How to update

1. Save your drawing and back up your settings and Designs folder. Reloading Sharpie ends your current sync session and clears temporary marks.
2. Use the [regular Sharpie repository](../README.md#install-in-dalamud). Enable plugin testing in Dalamud, open `/xlplugins`, right-click **Sharpie Studio** and enable **Receive plugin testing versions**.
3. Reopen the installer, update and check that `/sharpie` shows **Sharpie Studio Testing 0.2.6.1**. If you already use the [separate testing feed](pluginmaster.json), update there. Keep only one copy installed.

## What to check

- **Male Hrothgar with hrBody 3 4K** — Place a small mark, wait for confirmation, then place a second one while moving the mouse. Watch for a pause or a downward camera jump.
- **Vanilla Lalafell** — Try both clans and both models. Check that the stamp lands on the visible skin.
- **Other affected skins** — Check female Highlander, Roegadyn, Raen, Hrothgar and Viera, plus male Roegadyn. Compare with a character that worked before.
- **With a friend** — Check the mark from both sides, add a second mark, then leave and return. Check that the first mark is still visible and that removing it clears it.

Update each PC you want to test. If a character redraws during placement, wait for the model to settle and aim again. Sharpie still protects other players who share a live skin texture.

[Report a problem](https://github.com/mendeko/Sharpie-Test/issues/new) with the version, body type, whether it happened on a first or repeated click, and the short Sharpie message. Leave out names, full logs, settings files, paths and private artwork.

## Testing builds

| Version | Notes | Files |
| --- | --- | --- |
| **0.2.6.1** | Current testing build | [Plugin](SharpieStudio-0.2.6.1-dist.zip) · [Source](SharpieStudio-0.2.6.1-source.zip) |
| 0.2.5.4 | Restores stamps after redraws | [Plugin](SharpieStudio-0.2.5.4-dist.zip) · [Source](SharpieStudio-0.2.5.4-source.zip) |
| 0.2.5.3 | Stamps can disappear after a redraw | [Plugin](SharpieStudio-0.2.5.3-dist.zip) · [Source](SharpieStudio-0.2.5.3-source.zip) |

To return to official releases, use the regular repository and turn off **Receive plugin testing versions**. Check the installed version. Dalamud may require a reinstall to switch to a lower version.

**Sharpie Studio © 2026 Mendeko** · [GNU AGPLv3](../LICENSE)
