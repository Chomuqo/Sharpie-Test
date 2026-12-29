# Sharpie Studio · Testing 0.2.7.5

[Install Sharpie](../README.md#install-in-dalamud) · [Official guide](../release/README.md) · [Privacy](../README.md#sharing--privacy) · [Downloads](#downloads)

## Face and body converter

[Get the update](#get-the-update) · [Temporary cheek preview](#temporary-cheek-preview) · [What to report](#what-to-report)

Testing 0.2.7.5 can make a reusable asymmetric face or body mod from supported mirrored models. Sharpie does the UV and texture work. You decide whether to enable the result in Penumbra.

| In Export | What it saves |
| --- | --- |
| **UV Artwork** | Your own ink on a transparent PNG |
| **Skin copy** | Your skin with selected, permitted stamps baked into a PMP |
| **Converter** | A private PMP with a remapped model, material and textures, without any Sharpie marks |

1. **Scan.** Choose **My character**. Stop any temporary face preview. Keep your usual mods enabled. Choose **Export → Converter → Face** or **Body**. For a body, wear the pieces you want to convert. Choose all equipped skin or one piece such as the torso. Click **Scan my face** or **Scan my body**.
2. **Save.** Check which parts are ready and which have no significant mirrored overlap. Save the new `.pmp` within three minutes. A changed outfit, redraw or collection change may require a fresh scan. Closing the window or leaving the converter cancels pending work.
3. **Enable.** Click **Open layouts folder**. In Penumbra, import the PMP and enable it only for your personal collection. Keep the original mods enabled and give the conversion higher priority. Redraw once and wait for it to finish.
4. **Stamp.** Use **Draw** normally. Try different colors on opposite cheeks or shoulders. The new layout remains enabled when you remove your stamps. To go back, disable the conversion and redraw.

To convert both areas, make one PMP per area. Each body package is specific to the equipment models included in the scan. Changing outfits can bring back a mirrored layout. Disable an earlier conversion before regenerating it for a different sculpt, skin or model. If a piece is unsupported, select another piece and retry. **Copy scan details** copies a short report with no local file paths or character names.

**Personal use only.** The package includes copies of game or mod resources. Use only assets you have permission to copy. Keep it private. Sharpie saves it locally under `%LOCALAPPDATA%\Sharpie Studio\Exports\Layouts`. Sharpie does not install the package, change a collection, force a redraw or upload the converted assets. Other sync plugins may share installed files. A viewer using a different body layout may see different stamp placement.

### Get the update

1. Save your drawing. Reloading Sharpie ends the current sync session and clears temporary marks.
2. Using the [regular repository](../README.md#install-in-dalamud), enable plugin testing in Dalamud. In `/xlplugins`, right-click **Sharpie Studio**, enable **Receive plugin testing versions**, reopen the installer and update. If you already use the [separate testing feed](pluginmaster.json), update there. Keep one copy enabled.
3. Open `/sharpie` and check the title for **Testing 0.2.7.5**. Your existing privacy choice carries over on the same character and PC.

### Choose a stamp area

In **Draw**, select **My character** and use **Stamp area** beside **Controls**. Switching areas stops placement. Press **Stamp** to start again.

| Area | Where the ink lands | Sharing in Sharpie |
| --- | --- | --- |
| **Both** (default for yourself) | Face and body in one placement | The entire mark stays local, even if ink lands only on the body |
| **Face** | Primary face skin, including lips when they use that material | Only you see it |
| **Body** (default for other players) | Body surfaces | Existing sharing and import rules apply |

Choose **Body** to share an eligible self-stamp. In **Both**, you can still stamp an available body surface when the face is unavailable.

### Temporary cheek preview

You can also try a temporary face layout without saving a mod. This update handles tiny edge overshoots on distant face models and can keep usable texture levels when a smaller normal or mask level is damaged.

**Before starting**, use a dedicated Penumbra collection assigned only to yourself. Other sync plugins may share temporary files. Check their settings first. Regular placement continues to use your original face until you enable this preview.

1. Finish placement and remove existing face marks. On your own character, open **Draw → Controls → Check and separate cheeks**. If Sharpie detects no substantial overlap, leave the original face in place.
2. Wait for **Cheeks separated**. Sharpie requests a redraw and checks the model, material, base, normal and mask. It keeps the unpainted copies in a temporary local folder and applies your ink in memory. Your original files and collection assignments stay unchanged.
3. Choose **Face**. Place a red L on one cheek and a blue dot on the other. Turn your head, smile, blink and zoom out and back in. Check both marks, the center of the face, makeup, face paint and shading. Compare the first stamp with the next for any camera jump or freeze.
4. In **Both**, cross the jaw and neck with one line. Check the join, the single entry under **Marks** and whether **Undo last stamp** removes both parts.
5. Remove the last face mark to restore the original face. Before stamping, you can also choose **Stop face preview**. An unused preview expires after three minutes. A Glamourer change or redraw can end it. Remove hidden face marks before preparing another copy.

**Limits.** This preview needs a readable face model, a standard primary skin material and three supported textures up to 4096 × 4096 each. Edge crossings can extend up to 5% past each side when all three maps repeat. The temporary copy must fit within 8192 pixels on each axis. A 4096-pixel-wide map has no room for a horizontal border. Shared resources, custom materials and unusual UV layouts may prevent conversion. Separate eyes, hair and accessories can cover a mark. Use **Export → UV Artwork** to save eligible ink. Skin Copy cannot install a temporary face layout. A crash may leave unpainted copies in Sharpie’s FacePreview folder.

### What to report

Include your race, clan, face number or equipment piece and whether the model or skin is modded. Tell us if you see mirroring, gaps or changes in shading, especially when zooming out.

- For a saved layout, use **Export → Converter → Copy scan details** after the scan.
- For a temporary face preview, use **Draw → Controls → Copy face details**.
- For a misplaced or slow stamp, use **Draw → Copy details** right after placing it.

Reports stay on your clipboard until you share them. [Report a problem](https://github.com/mendeko/Sharpie-Test/issues/new) without including your PMP, player names, file paths, private artwork or full logs.

## Downloads

**Testing 0.2.7.5** · [Plugin ZIP](SharpieStudio-0.2.7.5-dist.zip) · [Matching source](SharpieStudio-0.2.7.5-source.zip) · [Checksums](SHA256SUMS)

The source ZIP includes the guide, tests and build instructions. To return to Official, use the regular repository, turn off **Receive plugin testing versions** and check the installed version in `/xlplugins`.

**Sharpie Studio © 2026 Mendeko** · [GNU AGPLv3](../LICENSE)
