# Sharpie Studio · Testing 0.2.7.1

[Install Sharpie](../README.md#install-in-dalamud) · [Official guide](../release/README.md) · [Privacy](../README.md#sharing--privacy) · [Downloads](#downloads)

## Face stamping preview

Try a stamp on your cheek or draw a single line across your jaw and neck. The preview uses the face your character currently wears. We’re testing alignment and performance across all eight races, including vanilla and modded faces.

### Get the update

1. Save your drawing. Reloading Sharpie ends the current sync session and clears temporary marks.
2. Using the [regular repository](../README.md#install-in-dalamud), enable plugin testing in Dalamud. In `/xlplugins`, right-click **Sharpie Studio**, enable **Receive plugin testing versions**, reopen the installer and update. If you already use the [separate testing feed](pluginmaster.json), update there. Keep one copy enabled.
3. Open `/sharpie` and check the title for **Testing 0.2.7.1**. Your privacy choice from Official 0.2.7.0 or Testing 0.2.6.7 carries over on the same character and PC.

### Choose a surface

In **Draw**, select **My character**. Use the menu between **Controls** and **Stamp**. Switching surfaces stops placement. Press **Stamp** to start again.

| Mode | Where the ink lands | Sharing in Sharpie |
| --- | --- | --- |
| **Body** | Usual body surfaces | Existing sharing and import rules apply |
| **Face** | Primary face skin only | Only you see it |
| **Both** | Face and body in one overlay | The entire placement stays local, even if ink lands only on the body |

**Both** can paint across two texture sheets as one mark. **Undo last stamp** removes both parts. **Face** skips the body mesh and is a good starting point on slower PCs. Changing targets returns you to **Body**.

### What to check

- Stamp a small L on one cheek. Turn your head and try an expression. Check for mirroring, gaps or changes in skin color. With shortcuts on, hold **Shift** by default to inspect the mesh.
- In **Both**, cross the jaw and neck with one line. Check the join, the single entry under **Marks** and the two sheets under **Export → UV Artwork** if both received ink. Try undo.
- Switch faces with Glamourer and back. Check that ink stays off incompatible faces and comes back on the original. Compare a first placement with a repeat and note any camera jump or freeze.

Eyes, hair and accessories are separate from the primary skin. They can cover a mark. Shared textures or custom material names can prevent placement. Reused UVs can mirror ink. Exported skin mods can be shared by other plugins if you install them.

[Report a problem](https://github.com/mendeko/Sharpie-Test/issues/new) with the selected mode, race, clan, face number if known, and whether you used vanilla or modded skin. After a failed click, include **Draw → Copy details**. The report stays on your clipboard until you share it. Leave out player names, private artwork, file paths and full logs.

## Downloads

**Testing 0.2.7.1** · [Plugin ZIP](SharpieStudio-0.2.7.1-dist.zip) · [Matching source](SharpieStudio-0.2.7.1-source.zip) · [Checksums](SHA256SUMS)

The source ZIP includes the guide, tests and build instructions. To return to Official, use the regular repository, turn off **Receive plugin testing versions** and check the installed version in `/xlplugins`.

**Sharpie Studio © 2026 Mendeko** · [GNU AGPLv3](../LICENSE)
