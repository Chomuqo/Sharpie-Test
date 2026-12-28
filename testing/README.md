# Sharpie Studio · Testing 0.2.6.7

[Install Sharpie](../README.md#install-in-dalamud) · [Official guide](../release/README.md) · [Privacy](../README.md#sharing--privacy) · [Downloads](#downloads)

**This update asks you to review privacy again.** Sync starts off for each character, including previously connected characters. You can stay offline immediately. The review keeps your saved designs, rules and connection key.

## What changed

- **Redraws.** Removing someone else’s mark while a skin reloads could also clear yours. Remaining marks can now return when that skin is ready. Removing several artists during disconnect takes one cleanup pass per character.
- **Textures.** Recent skins stay in the cache ahead of unused ones. Direct BC7 reads need one fewer full-size copy. A 2048 × 2048 skin saves about 16 MiB of temporary allocations on this path.
- **Privacy.** The overview and details explain the service, saved identifiers, official stamp downloads and how to withdraw shared work. **Draw → Copy details** still only copies to your clipboard.

## How to update

1. Save your drawing and back up your settings and Designs folder. Reloading the plugin ends your sync session and clears temporary marks.
2. Use the [regular repository](../README.md#install-in-dalamud). Enable plugin testing in Dalamud. In `/xlplugins`, right-click **Sharpie Studio** and enable **Receive plugin testing versions**. If you already use the [separate testing feed](pluginmaster.json), update there. Keep only one copy installed.
3. Reopen the installer and update. In game, type `/sharpie` and check for **Sharpie Studio Testing 0.2.6.7**. Official 0.2.6.0 shares the same sync service.

## What to check

- **Privacy.** Close the notice once without choosing. Reopen it and try **Stay offline**. When ready, open **Access → Review privacy choices**. The first online choice requires 30 seconds of visible review and a click on **Enable sync**. Reopening after a choice should remember it on that character.
- **Installer.** **Settings** opens **Access**. Close Studio and click **Open** to go to **Draw**. Try `/sharpie` to return to the last tab. Check that a drawing survives switching tabs.
- **Marks.** Keep a self-stamp while a friend withdraws theirs during a redraw. Check the remaining mark on the skin and in **Marks**. The withdrawn mark should stay gone. Try disconnecting and reconnecting as the artist, then as the wearer.
- **Skin and export.** Try a small asymmetric stamp. Compare the skin outside it with the original, preview an eligible skin copy and remove the mark. Report a freeze, camera jump, color shift or missing section.

**Changing bodies** can hide ink when Sharpie detects a different layout. You can remove hidden marks under **Marks**. Returning to the original appearance can restore eligible marks with their original timer. Some vanilla bodies, including Lalafell, share texture coordinates across both sides. A stamp can mirror there. This update leaves that mapping unchanged.

### Reporting an issue

[Report a problem](https://github.com/mendeko/Sharpie-Test/issues/new) with your version, steps and what you saw. For a stamp issue, include the body type, whether you used Glamourer and the line from **Draw → Copy details** after the attempt. Leave out player names, full logs, file paths and private artwork.

## Downloads

**Testing 0.2.6.7** · [Plugin ZIP](SharpieStudio-0.2.6.7-dist.zip) · [Matching source](SharpieStudio-0.2.6.7-source.zip) · [Checksums](SHA256SUMS)

The source ZIP includes the guide, tests and build instructions.

To return to Official, use the regular repository and turn off **Receive plugin testing versions**. Check the installed version. Dalamud may require a reinstall to switch to a lower version. Switching privacy revisions can prompt you again.

**Sharpie Studio © 2026 Mendeko** · [GNU AGPLv3](../LICENSE)
