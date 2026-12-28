# Sharpie Studio · Testing 0.2.6.6

[Official release 0.2.6.0](../README.md#install-in-dalamud) · [Studio guide](../release/README.md) · [Checksums](SHA256SUMS)

**New in the Dalamud installer.** Once you’re in game, expand **Sharpie Studio** in `/xlplugins`. **Open** now takes you to **Draw**, even if you closed Studio on a different tab. **Settings** opens **Access** with Privacy Mode, permissions and alerts. Both buttons expand a collapsed window. Use `/sharpie` to return to the last tab you used. Opening Settings stops active placement and keeps your drawing. If you still need to review privacy, that prompt comes first.

You can still sync with the official 0.2.6.0 build. Some vanilla bodies use the same texture area on both sides, so a stamp can appear mirrored. This update leaves that mapping unchanged.

**Changing bodies?** If the new body appears to use a different skin layout, Sharpie hides affected ink and labels it in **Marks**. You can remove hidden marks. Switch back to see marks that are still active. The original timer keeps running. Each player’s skin setup can affect what they see.

## How to update

1. Save your drawing and back up your settings and Designs folder. Reloading Sharpie ends your current sync session and clears temporary marks.
2. Use the [regular Sharpie repository](../README.md#install-in-dalamud). Enable plugin testing in Dalamud, open `/xlplugins`, right-click **Sharpie Studio** and enable **Receive plugin testing versions**.
3. Reopen the installer, update and check that `/sharpie` shows **Sharpie Studio Testing 0.2.6.6**. If you already use the [separate testing feed](pluginmaster.json), update there. Keep only one copy installed.

## What to check

- **Open.** Click **Settings**, close Studio with **X**, then click **Open**. Check that **Draw** appears. Try **Open** again while viewing **Library** and check that your drawing is intact.
- **Settings.** Collapse Studio and click **Settings**. Check that Studio expands on **Access** with Privacy Mode visible.
- **Command.** Close Studio on **Access** and type `/sharpie`. Check that it reopens on **Access**.

### Reporting an issue

For installer issues, include your version, which button you clicked and what happened. For stamp issues, after a placement attempt use **Draw → Copy details** at the bottom of the window. This copies the result, timings, texture lookup method, pixel source and count of skipped hair sections to your clipboard. You choose whether to share it. [Report a problem](https://github.com/mendeko/Sharpie-Test/issues/new) with that line, the body type, whether you used Glamourer and what you saw. Leave out player names, full logs, file paths and private artwork.

## Testing builds

| Version | Notes | Files |
| --- | --- | --- |
| **0.2.6.6** | Open goes straight to Draw | [Plugin](SharpieStudio-0.2.6.6-dist.zip) · [Source](SharpieStudio-0.2.6.6-source.zip) |
| 0.2.6.5 | Open and Settings in the Dalamud installer | [Plugin](SharpieStudio-0.2.6.5-dist.zip) · [Source](SharpieStudio-0.2.6.5-source.zip) |
| 0.2.6.4 | Female Hrothgar skin color and Skin Copy | [Plugin](SharpieStudio-0.2.6.4-dist.zip) · [Source](SharpieStudio-0.2.6.4-source.zip) |

To return to official releases, use the regular repository and turn off **Receive plugin testing versions**. Check the installed version. Dalamud may require a reinstall to switch to a lower version.

**Sharpie Studio © 2026 Mendeko** · [GNU AGPLv3](../LICENSE)
