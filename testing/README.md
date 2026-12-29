# Sharpie Studio · Testing 0.2.7.7

[Install Sharpie](../README.md#install-in-dalamud) · [Official guide](../release/README.md) · [Privacy](../README.md#sharing--privacy) · [Downloads](#downloads)

[Get the update](#get-the-update) · [Face sync](#face-sync) · [Converter](#face-and-body-converter) · [Diagnostics](#diagnostics)

## Get the update

1. Save your drawing. Reloading Sharpie ends the current sync session and clears temporary marks.
2. Using the [regular repository](../README.md#install-in-dalamud), enable plugin testing in Dalamud. In `/xlplugins`, right-click **Sharpie Studio**, enable **Receive plugin testing versions**, reopen the installer and update. If you already use the [separate testing feed](pluginmaster.json), update there. Keep one copy enabled.
3. Open `/sharpie` and check the title for **Testing 0.2.7.7**. Your existing privacy choice carries over on the same character and PC.

## Face sync

**Face sync starts off on every connection.** To share new drawings, connect and open **Access → Face and Both → Face sync for this session**. This uses your existing viewers, paint permissions and review rules. Your saved privacy choices stay in place. You can still see compatible work on others under **Access → Show artwork on other players** without sharing your own.

In **Draw**, choose **My character**. **Stamp area** defaults to **Both** for you and **Body** for other people. Changing the area stops placement. Click **Stamp** to resume.

| Stamp area | What it paints | Who sees the new mark in Sharpie |
| --- | --- | --- |
| **Both** | Face and body in a single placement | Local until you opt in, even for ink that lands entirely on the body |
| **Face** | Primary face skin, including lips when they use that material | Local until you opt in |
| **Body** | Body surfaces | Usual sharing and artwork rules |

A line across the jaw and neck can use two sheets and still occupies one of the 13 spots. **Undo last stamp** removes both parts. If the face is unavailable in Both mode you can still stamp an available body surface. Use Face to check the face on its own.

### Who can see a face stamp?

- **On yourself** you also need an audience in Access. With private viewers, your self-stamps stay local. Turning on Face sync never resends earlier placements. Imported artwork, including drawings mixed with an import, stays local.
- **On a paired player** both players must enable Face sync to use Face or Both. Ask first still requires permission to aim and a review of the resulting stamp. Existing automatic permissions still work. The wearer chooses who can see it.
- **While viewing** your client checks the locally loaded face against a short layout code in the stamp. A matching conversion works even if your local files have different names. The plugin sends projected ink and the code. It never sends a face model, skin, makeup or PMP. It does not install a conversion on anyone else’s PC.
- **Different layouts** can occur when one person sees a converted face and another sees the original. Sharpie hides the entire affected stamp, including any connected body piece, until a matching face is available. A different layout on the wearer can cancel a pending placement. Ordinary body-only artwork remains independent. On a mirrored face, stamps still mirror. Use **Convert & Export → Converter** to make a reusable layout for one-sided marks.
- **Turning the switch off** stops new Face and Both shares. To remove a stamp already shared, use **Marks**. The usual two-hour maximum, viewing rules, blocks and withdrawal controls apply.

The temporary cheek preview has been retired. Drawing and viewing a stamp do not trigger a Penumbra redraw. To use a new converter PMP, import and enable it yourself and redraw once.

## When stamps show on both sides

Select your own character in **Draw** and aim at a cheek, shoulder, hand, leg or foot. Some models use the same texture pixels on both sides. Sharpie checks the area under the cursor in the background and remembers the result for that model and material.

| Below Stamp area | What you can do |
| --- | --- |
| **This face may mirror stamps** | Choose **Convert face** to open the face converter. |
| **Torso**, **Hands**, **Legs** or **Feet** may mirror stamps | Choose **Convert body** to open the body converter with that piece selected. |
| **Sharpie layout active** in green | Stamp normally. To keep selected marks, use **Convert & Export → Skin copy** and keep the conversion enabled underneath it. |
| **One-sided stamps** | Open **Face converter** or **Body converter** to check manually. The general body shortcut selects **All equipped skin**. |

In **Both**, the tip follows the surface you aim at. Move back to Draw to click the shortcut. A shortcut stops placement and opens the converter. Your drawing stays on the canvas. You choose when to scan, save and install. If you like mirrored stamps, choose **Dismiss** to hide the tip for that piece until your target or drawn appearance changes.

The quick check estimates overlap on the visible model. Some custom materials or hidden areas may give no hint. Use a manual scan if you still see a duplicate. The converter checks all detail levels and maps before offering a package.

## Face and body converter

Testing 0.2.7.7 can make a reusable asymmetric face or body mod from supported mirrored models. Sharpie does the UV and texture work. You decide whether to enable the result in Penumbra.

| In Convert & Export | What it saves |
| --- | --- |
| **UV Artwork** | Your own ink on a transparent PNG |
| **Skin copy** | Your skin with selected, permitted stamps baked into a PMP |
| **Converter** | A private PMP with a remapped model, material and textures, without any Sharpie marks |

1. **Scan.** Choose **My character**. Keep your usual mods enabled. Choose **Convert & Export → Converter → Face** or **Body**. For a body, wear the pieces you want to convert. Choose all equipped skin or one piece such as the torso. Click **Scan my face** or **Scan my body**.
2. **Save.** Check which parts are ready and which have no significant mirrored overlap. Save the new `.pmp` within three minutes. A changed outfit, redraw or collection change may require a fresh scan. Closing the window or leaving the converter cancels pending work.
3. **Enable.** Click **Open layouts folder**. In Penumbra, import the PMP and enable it only for your personal collection. Keep the original mods enabled and give the conversion higher priority. Redraw once and wait for it to finish.
4. **Stamp.** Use **Draw** normally. Try different colors on opposite cheeks or shoulders. The new layout remains enabled when you remove your stamps. To go back, disable the conversion and redraw.

To convert both areas, make one PMP per area. Each body package is specific to the equipment models included in the scan. Changing outfits can bring back a mirrored layout. Disable an earlier conversion before regenerating it for a different sculpt, skin or model. If a piece is unsupported, select another piece and retry. Open **Diagnostics** at the bottom of the window to review both scan reports.

**Personal use only.** The package includes copies of game or mod resources. Use only assets you have permission to copy. Keep it private. Sharpie saves it locally under `%LOCALAPPDATA%\Sharpie Studio\Exports\Layouts`. Sharpie does not install the package, change a collection, force a redraw or upload the converted assets. Other sync plugins may share installed files. A viewer using a different body layout may see different stamp placement.

## Diagnostics

Open **Diagnostics** at the bottom of **Draw** or **Convert & Export**. Review the snapshot and select **Copy full report** to put it on the clipboard. **Refresh** takes a new snapshot. The report combines your current appearance type, sync status, the last placement and earlier attempts when available, and the latest face and body scans. It includes race, sex and face number when available. Sharpie excludes names, paths, keys, layout identifiers and artwork and does not upload the report.

In Both mode, `faceUV` and `bodyUV` show separate dimensions and coordinate ranges. They can include nearby triangles hidden behind the selected area. `face=1` means ink reached a face sheet. For a miss, `faceStage` is the last check reached. In converter reports, `border=U`, `V` or `UV` identifies the padded axes. A result of `normalMips=1/11 invalidMip=1` means the full-size normal was retained and its first smaller level was invalid.

## What to report

Try different marks on each cheek and a line across the jaw and neck. Check that one undo removes the whole line. If a friend sees something different, compare the client versions, active face layouts and viewer settings.

[Report a problem](https://github.com/mendeko/Sharpie-Test/issues/new) with the steps, the expected result and what each person saw. Review the diagnostics before posting. Keep personal files, PMPs, artwork, names and full logs private.

## Downloads

**Testing 0.2.7.7** · [Plugin ZIP](SharpieStudio-0.2.7.7-dist.zip) · [Matching source](SharpieStudio-0.2.7.7-source.zip) · [Checksums](SHA256SUMS)

The source ZIP includes the guide, tests and build instructions. To return to Official, use the regular repository, turn off **Receive plugin testing versions** and check the installed version in `/xlplugins`.

**Sharpie Studio © 2026 Mendeko** · [GNU AGPLv3](../LICENSE)
