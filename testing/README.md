# Sharpie Studio · Testing 0.2.6.7

[Install Sharpie](../README.md#install-in-dalamud) · [Official guide](../release/README.md) · [Privacy](../README.md#sharing--privacy) · [Downloads](#downloads)

**Testing 0.2.6.7 has graduated to [Official 0.2.7.0](../release/README.md).** Both versions have the same features, sync service and privacy notice. If you already made a privacy choice on this character and PC, it carries over. There is no newer test build at the moment.

## What changed

- **Redraws.** Removing someone else’s mark while a skin reloads could also clear yours. Remaining marks can now return when that skin is ready. Removing several artists during disconnect takes one cleanup pass per character.
- **Textures.** Recent skins stay in the cache ahead of unused ones. Direct BC7 reads need one fewer full-size copy. A 2048 × 2048 skin saves about 16 MiB of temporary allocations on this path.
- **Privacy.** The overview and details explain the service, saved identifiers, official stamp downloads and how to withdraw shared work. **Draw → Copy details** still only copies to your clipboard.

## Choosing a channel

- **For the current release**, save your drawing, use the [regular repository](../README.md#install-in-dalamud) and update to **0.2.7.0** in `/xlplugins`. Turn off **Receive plugin testing versions** to stay on Official.
- **For future tests**, watch this page. The regular feed will offer the testing option again when a newer preview is ready. The [separate testing feed](pluginmaster.json) still serves **0.2.6.7**.

Keep only one copy installed. Reloading the plugin ends your current sync session and clears temporary marks.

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

**Sharpie Studio © 2026 Mendeko** · [GNU AGPLv3](../LICENSE)
