# Sharpie Studio · Testing 0.2.6.2

[Official release 0.2.6.0](../README.md#install-in-dalamud) · [Studio guide](../release/README.md) · [Checksums](SHA256SUMS)

Sharpie now follows repeating textures on supported skin materials, including some Bibo+ tops and hands. It uses less temporary memory for small stamps on large skins. Testing can still sync with the official 0.2.6.0 build.

**Changing bodies?** If the new body appears to use a different skin layout, Sharpie hides affected ink and labels it in **Marks**. You can remove hidden marks. Switch back to see marks that are still active. The original timer keeps running. Each player’s skin setup can affect what they see.

## How to update

1. Save your drawing and back up your settings and Designs folder. Reloading Sharpie ends your current sync session and clears temporary marks.
2. Use the [regular Sharpie repository](../README.md#install-in-dalamud). Enable plugin testing in Dalamud, open `/xlplugins`, right-click **Sharpie Studio** and enable **Receive plugin testing versions**.
3. Reopen the installer, update and check that `/sharpie` shows **Sharpie Studio Testing 0.2.6.2**. If you already use the [separate testing feed](pluginmaster.json), update there. Keep only one copy installed.

## What to check

- **Vanilla Lalafell.** Start with no marks. Try a small L on a visible forearm. Compare a native Lalafell with a Glamourer transformation if possible.
- **Body changes.** Place a mark on your usual body, switch to Lalafell and switch back. Check for stripes, duplicate marks or a changed timer. Repeat and remove the mark while transformed. It should stay gone.
- **Bibo+ and other skins.** Compare tops, hands and feet. Check a familiar working skin and a redirected one. With a friend’s permission, check the result from both sides.
- **Male Hrothgar with hrBody 3 4K.** Try a first stamp and a repeat. Wait for confirmation between clicks. Watch for a pause or a camera dip with the mouse still and moving.

### Reporting an issue

After a placement attempt, use **Draw → Copy details** at the bottom of the window. This copies the result and timings to your clipboard. You choose whether to share it. [Report a problem](https://github.com/mendeko/Sharpie-Test/issues/new) with that line, the body type, whether you used Glamourer and what you saw. Leave out player names, full logs, file paths and private artwork.

## Testing builds

| Version | Notes | Files |
| --- | --- | --- |
| **0.2.6.2** | Current testing build | [Plugin](SharpieStudio-0.2.6.2-dist.zip) · [Source](SharpieStudio-0.2.6.2-source.zip) |
| 0.2.6.1 | Skin detection and background preparation | [Plugin](SharpieStudio-0.2.6.1-dist.zip) · [Source](SharpieStudio-0.2.6.1-source.zip) |
| 0.2.5.4 | Restores stamps after redraws | [Plugin](SharpieStudio-0.2.5.4-dist.zip) · [Source](SharpieStudio-0.2.5.4-source.zip) |

To return to official releases, use the regular repository and turn off **Receive plugin testing versions**. Check the installed version. Dalamud may require a reinstall to switch to a lower version.

**Sharpie Studio © 2026 Mendeko** · [GNU AGPLv3](../LICENSE)
