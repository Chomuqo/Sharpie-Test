# Sharpie Studio · Testing 0.2.6.3

[Official release 0.2.6.0](../README.md#install-in-dalamud) · [Studio guide](../release/README.md) · [Checksums](SHA256SUMS)

**Male Hrothgar with hrBody 3.** Sharpie skips separate hair layers that could block skin stamps or send part of a design to the wrong place. Opaque fur can still cover the skin underneath.

**Vanilla Lalafell and male Roegadyn.** Sharpie can now check the game material for the correct texture settings when the live sampler is unavailable. This targets the “Couldn’t map ink” error. Both changes run locally and still need in-game testing. You can sync with the official 0.2.6.0 build.

**Changing bodies?** If the new body appears to use a different skin layout, Sharpie hides affected ink and labels it in **Marks**. You can remove hidden marks. Switch back to see marks that are still active. The original timer keeps running. Each player’s skin setup can affect what they see.

## How to update

1. Save your drawing and back up your settings and Designs folder. Reloading Sharpie ends your current sync session and clears temporary marks.
2. Use the [regular Sharpie repository](../README.md#install-in-dalamud). Enable plugin testing in Dalamud, open `/xlplugins`, right-click **Sharpie Studio** and enable **Receive plugin testing versions**.
3. Reopen the installer, update and check that `/sharpie` shows **Sharpie Studio Testing 0.2.6.3**. If you already use the [separate testing feed](pluginmaster.json), update there. Keep only one copy installed.

## What to check

- **Male Hrothgar.** Try a small L on the chest, shin and knee. Check that the whole shape appears where you aimed. Repeat at an angle. Watch for a pause or camera dip on a 4K texture.
- **Vanilla Lalafell and male Roegadyn.** Try a fresh L on each forearm. Check the direction and whether a copy appears on the other side. Compare a native appearance with a Glamourer transformation if you can.
- **Working skins.** Repeat on a familiar skin. Check that the stamp stays in place after a redraw and disappears when removed.

### Reporting an issue

After a placement attempt, use **Draw → Copy details** at the bottom of the window. This copies the result, timings, texture lookup method and count of skipped hair sections to your clipboard. You choose whether to share it. [Report a problem](https://github.com/mendeko/Sharpie-Test/issues/new) with that line, the body type, whether you used Glamourer and what you saw. Leave out player names, full logs, file paths and private artwork.

## Testing builds

| Version | Notes | Files |
| --- | --- | --- |
| **0.2.6.3** | Current testing build | [Plugin](SharpieStudio-0.2.6.3-dist.zip) · [Source](SharpieStudio-0.2.6.3-source.zip) |
| 0.2.6.2 | Repeating skin textures and body changes | [Plugin](SharpieStudio-0.2.6.2-dist.zip) · [Source](SharpieStudio-0.2.6.2-source.zip) |
| 0.2.6.1 | Skin detection and background preparation | [Plugin](SharpieStudio-0.2.6.1-dist.zip) · [Source](SharpieStudio-0.2.6.1-source.zip) |

To return to official releases, use the regular repository and turn off **Receive plugin testing versions**. Check the installed version. Dalamud may require a reinstall to switch to a lower version.

**Sharpie Studio © 2026 Mendeko** · [GNU AGPLv3](../LICENSE)
