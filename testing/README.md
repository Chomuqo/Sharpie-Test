# Sharpie Studio · Testing 0.2.2.13

Draw or import a design and stamp it on yourself or a friend. Open with `/sharpie`.

## Get the update

Use the [usual repository](../README.md#install-in-dalamud). In Dalamud, enable plugin testing, then right-click **Sharpie Studio** in `/xlplugins` and check **Receive plugin testing versions**. Reopen the installer and update to **0.2.2.13**. Keep other copies of Sharpie disabled.

Sync starts automatically. Testing versions 0.2.2.6, 0.2.2.7, 0.2.2.10, 0.2.2.11, 0.2.2.12 and 0.2.2.13 use the same server. The official build and earlier tests use separate services.

## Test a cheek stamp

1. Open `/sharpie`, select yourself and draw a small asymmetric mark. Choose **Stamp** and zoom in.
2. Aim at an exposed cheek or forehead. Look for **Face** beside the cursor before clicking. Try the smaller end of **Stamp size** for fine details.
3. Aim at hair, eyelashes and ordinary clothing. Those surfaces should block painting. Try a **Body** stamp on an exposed shoulder, cover it and uncover it again. The stamp should stay on skin.
4. To test sharing, update both players. A third player on the new version should see the face mark only after approval and mutual pairing. Older builds can still share body stamps.

Face and body marks use the same permissions and share 13 spots. If Sharpie cannot verify the skin or another character shares its texture, it may skip the mark. Transparent edges can block placement. Custom face layouts can mirror or shift cheek marks.

## Test a sheer outfit

Look for **Body under fabric** on outfits that use the stockings shader and provide skin coordinates (UV3). Place a small mark and change outfits to check the underlying skin. The fabric keeps its original texture and can hide the mark. Sharpie skips unsupported mappings. A mod with mismatched coordinates can display a mark in the wrong place.

## Choosing colors

In **Draw**, the **Basic colors** swatches stay below the canvas. Click **Advanced colors** halfway down the right edge to open the full palette. The wheel, hex and RGB fields, saturation, brightness, opacity, Favorites and Recent all slide out together. Click the same tab to hide the panel and keep your ink.

## Live brush preview

Hover over **Brush size** or drag the slider. A turquoise ring shows the brush edge and the color inside shows how the ink fades. The eraser has a pink ring. Move back over the canvas to see the outline at your pointer. The preview leaves the drawing and undo history untouched.

## Also in testing

- The arrow next to **X** collapses Studio to a title bar. Click it again to restore the window. You can keep placing stamps while collapsed. Press **Esc** while aiming in the game world to stop.
- **Marks → Clear all** removes marks from your body. Review the count and confirm. Check **Include locked marks** if you also want those removed. Pending requests and marks on other players stay put.
- **Stamp placement** replaces Fit. Drag the alignment slider to switch to Manual, or choose **Auto** to reset body alignment.
- Newly placed pictures have smoother edges and less visible skin seams. Remove and place an old picture again to see the change.
- Large images with empty areas use less memory. If a stamp disappears, check **Access** on the recipient's side for a cache warning or session block. You can retry the same picture without editing it.

## Frame rate test

This build checks nearby characters together and skips repeated skin lookups while stamps stay in place.

Compare FPS from the same camera angle before stamping, with a stamp visible, and after removing it. End placement with **Esc** and close Studio before each reading. If the slowdown persists, include the number of marked characters and whether changing gear affected it.

## Who sees my stamps?

With **Ask first**, only the artist and recipient see a pending request. The artist gets a reply when you decide.

- **Accept** shares the stamp with nearby testers paired with both players through PlayerSync or Lightless.
- **Decline** removes it. Use **Marks** to remove an accepted stamp later.
- **Access** lets you set a default, edit individual rules and turn off automatic sync. Blocks carry over. Review past approvals before allowing someone again.

The 13 slots include pending stamps. Pending requests expire after 15 minutes. Shared stamps last up to two hours and clear sooner if the artist or recipient disconnects or loses pairing. Saving a separate copy requires permission. Start low when trying the eight louder alerts.

## Testing notes

Test with trusted friends. The first installation to connect claims the character for this test. Keep your settings on the original PC. Resetting plugin data or switching PCs can interrupt access. This test cannot verify ownership of a game account.

Studio sends a connection key, character and nearby pair IDs, cropped art, placement and approval details while enabled. Closing the window leaves sync running. Skin files, paths and the design library stay on your PC.

[Testing ZIP](SharpieStudio-0.2.2.13-dist.zip) · [Source and build instructions](SharpieStudio-0.2.2.13-source.zip) · [Checksums](SHA256SUMS)

[Previous test 0.2.2.12](SharpieStudio-0.2.2.12-dist.zip) · [Previous source](SharpieStudio-0.2.2.12-source.zip)

[Earlier test 0.2.2.11](SharpieStudio-0.2.2.11-dist.zip) · [Earlier source](SharpieStudio-0.2.2.11-source.zip)

[Earlier test 0.2.2.10](SharpieStudio-0.2.2.10-dist.zip) · [Earlier source](SharpieStudio-0.2.2.10-source.zip)

[Earlier test 0.2.2.7](SharpieStudio-0.2.2.7-dist.zip) · [Earlier source](SharpieStudio-0.2.2.7-source.zip)

[Earlier test 0.2.2.6](SharpieStudio-0.2.2.6-dist.zip) · [Earlier source](SharpieStudio-0.2.2.6-source.zip)

[Earlier test 0.2.2.3](SharpieStudio-0.2.2.3-dist.zip) · [Earlier source](SharpieStudio-0.2.2.3-source.zip)

**Sharpie Studio © 2026 Mendeko** · [GNU AGPLv3](../LICENSE)
