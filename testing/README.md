# Sharpie Studio · Testing 0.2.7.2

[Install Sharpie](../README.md#install-in-dalamud) · [Official guide](../release/README.md) · [Privacy](../README.md#sharing--privacy) · [Downloads](#downloads)

## Separate cheeks preview

If a single stamp shows up on both cheeks, the face may use the same texture pixels on each side. Sharpie can flag likely mirroring as you aim. The new **Check and separate cheeks** option lets you try a temporary layout with independent sides. Please help test it on vanilla and modded faces.

### Get the update

1. Save your drawing. Reloading Sharpie ends the current sync session and clears temporary marks.
2. Using the [regular repository](../README.md#install-in-dalamud), enable plugin testing in Dalamud. In `/xlplugins`, right-click **Sharpie Studio**, enable **Receive plugin testing versions**, reopen the installer and update. If you already use the [separate testing feed](pluginmaster.json), update there. Keep one copy enabled.
3. Open `/sharpie` and check the title for **Testing 0.2.7.2**. Your existing privacy choice carries over on the same character and PC.

### Choose a stamp area

In **Draw**, select **My character** and use **Stamp area** beside **Controls**. Switching areas stops placement. Press **Stamp** to start again.

| Area | Where the ink lands | Sharing in Sharpie |
| --- | --- | --- |
| **Both** (default for yourself) | Face and body in one placement | The entire mark stays local, even if ink lands only on the body |
| **Face** | Primary face skin, including lips when they use that material | Only you see it |
| **Body** (default for other players) | Body surfaces | Existing sharing and import rules apply |

Choose **Body** to share an eligible self-stamp. In **Both**, you can still stamp an available body surface when the face is unavailable.

### Test one cheek

**Before starting**, use a dedicated Penumbra collection assigned only to yourself. Other sync plugins may share temporary files. Check their settings first. Regular placement continues to use your original face until you enable this preview.

1. Remove existing face marks. On your own character, open **Draw → Controls → Check and separate cheeks**. If Sharpie detects no substantial overlap, leave the original face in place.
2. Wait for **Cheeks separated**. Sharpie requests a redraw and checks the model, material, base, normal and mask. It keeps the unpainted copies in a temporary local folder and applies your ink in memory. Your original files and collection assignments stay unchanged.
3. Choose **Face**. Place a red L on one cheek and a blue dot on the other. Turn your head, smile and blink. Check both marks, the center of the face, makeup, face paint and shading. Compare the first stamp with the next for any camera jump or freeze.
4. In **Both**, cross the jaw and neck with one line. Check the join, the single entry under **Marks** and whether **Undo last stamp** removes both parts.
5. Remove the last face mark to restore the original face. Before stamping, you can also choose **Stop face preview**. An unused preview expires after three minutes. A Glamourer change or redraw can end it. Remove hidden face marks before preparing another copy.

**Limits.** This preview needs a readable face model, a standard primary skin material and three supported textures up to 4096 × 4096 each. Shared resources, custom materials and unusual UV layouts may prevent conversion. Separate eyes, hair and accessories can cover a mark. Use **Export → UV Artwork** to save eligible ink. Skin Copy cannot install a temporary face layout. A crash may leave unpainted copies in Sharpie’s FacePreview folder.

[Report a problem](https://github.com/mendeko/Sharpie-Test/issues/new) with your stamp area, race, clan, face number if known, vanilla or modded layout and the status shown in **Controls**. After a failed click, include **Draw → Copy details**. The report stays on your clipboard until you share it. Leave out player names, private artwork, file paths and full logs.

## Downloads

**Testing 0.2.7.2** · [Plugin ZIP](SharpieStudio-0.2.7.2-dist.zip) · [Matching source](SharpieStudio-0.2.7.2-source.zip) · [Checksums](SHA256SUMS)

The source ZIP includes the guide, tests and build instructions. To return to Official, use the regular repository, turn off **Receive plugin testing versions** and check the installed version in `/xlplugins`.

**Sharpie Studio © 2026 Mendeko** · [GNU AGPLv3](../LICENSE)
