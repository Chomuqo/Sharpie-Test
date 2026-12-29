# Sharpie Studio · Testing 0.2.7.4

[Install Sharpie](../README.md#install-in-dalamud) · [Official guide](../release/README.md) · [Privacy](../README.md#sharing--privacy) · [Downloads](#downloads)

## Separate cheeks preview

**What changed in 0.2.7.4**

- **Texture edges.** Some face models use pixels just beyond the edge of a texture. When the game repeats all three skin maps, Sharpie can add a narrow border to each temporary copy. This keeps the two cheeks separate as you zoom in and out.
- **Modded normal maps.** If the full-size image is valid but a smaller level is damaged, Sharpie keeps the usable levels in the temporary copy. Check the lighting up close and at a distance. Your original mod stays untouched.

These changes passed offline tests with generated models. Please retest **male Highlander faces 1 and 3**, **male Rava and Veena face 2** and **modded female Xaela faces** in game.

### Get the update

1. Save your drawing. Reloading Sharpie ends the current sync session and clears temporary marks.
2. Using the [regular repository](../README.md#install-in-dalamud), enable plugin testing in Dalamud. In `/xlplugins`, right-click **Sharpie Studio**, enable **Receive plugin testing versions**, reopen the installer and update. If you already use the [separate testing feed](pluginmaster.json), update there. Keep one copy enabled.
3. Open `/sharpie` and check the title for **Testing 0.2.7.4**. Your existing privacy choice carries over on the same character and PC.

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

1. Finish placement and remove existing face marks. On your own character, open **Draw → Controls → Check and separate cheeks**. If Sharpie detects no substantial overlap, leave the original face in place.
2. Wait for **Cheeks separated**. Sharpie requests a redraw and checks the model, material, base, normal and mask. It keeps the unpainted copies in a temporary local folder and applies your ink in memory. Your original files and collection assignments stay unchanged.
3. Choose **Face**. Place a red L on one cheek and a blue dot on the other. Turn your head, smile, blink and zoom out and back in. Check both marks, the center of the face, makeup, face paint and shading. Compare the first stamp with the next for any camera jump or freeze.
4. In **Both**, cross the jaw and neck with one line. Check the join, the single entry under **Marks** and whether **Undo last stamp** removes both parts.
5. Remove the last face mark to restore the original face. Before stamping, you can also choose **Stop face preview**. An unused preview expires after three minutes. A Glamourer change or redraw can end it. Remove hidden face marks before preparing another copy.

**Limits.** This preview needs a readable face model, a standard primary skin material and three supported textures up to 4096 × 4096 each. Edge crossings can extend up to 5% past each side when all three maps repeat. The temporary copy must fit within 8192 pixels on each axis. A 4096-pixel-wide map has no room for a horizontal border. Shared resources, custom materials and unusual UV layouts may prevent conversion. Separate eyes, hair and accessories can cover a mark. Use **Export → UV Artwork** to save eligible ink. Skin Copy cannot install a temporary face layout. A crash may leave unpainted copies in Sharpie’s FacePreview folder.

### What to report

- **Cheek check** — Use **Draw → Controls → Copy face details** after the check finishes, even if it fails. Include the face number, race, clan and whether the model or textures are modded.
- **Reading the report** — `border=U`, `border=V` or `border=UV` shows which edges needed extra pixels. For example, `normalMips=1/11 invalidMip=1` means Sharpie kept the full-size normal map because the first smaller level was invalid.
- **Slow first stamp** — In **Draw**, use **Copy details** after the first stamp, then again after the second. Include **Copy face details** if you also tried separation. Male Hellsguard face 2 and male Helions faces 2 and 3 are especially helpful for comparing preparation, redraw and stamp times.
- **Mirrored body stamps** — This preview changes only the face. Vanilla Lalafell bodies can still mirror stamps.

Both reports stay on your clipboard until you share them. [Report a problem](https://github.com/mendeko/Sharpie-Test/issues/new) without including player names, file paths, private artwork or full logs.

## Downloads

**Testing 0.2.7.4** · [Plugin ZIP](SharpieStudio-0.2.7.4-dist.zip) · [Matching source](SharpieStudio-0.2.7.4-source.zip) · [Checksums](SHA256SUMS)

The source ZIP includes the guide, tests and build instructions. To return to Official, use the regular repository, turn off **Receive plugin testing versions** and check the installed version in `/xlplugins`.

**Sharpie Studio © 2026 Mendeko** · [GNU AGPLv3](../LICENSE)
