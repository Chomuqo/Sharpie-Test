<p align="center">
  <img src="../studio-icon.png" width="64" height="64" alt="Sharpie Studio quill">
</p>
<h1 align="center">Sharpie Studio · Testing 0.2.7.14</h1>
<p align="center">
  <a href="../README.md#install-in-dalamud">Install</a> ·
  <a href="../release/README.md">Official guide</a> ·
  <a href="../README.md#sharing--privacy">Privacy</a> ·
  <a href="#what-to-report">Test checklist</a> ·
  <a href="#downloads">Downloads</a>
</p>

> [!NOTE]
> **Official 0.2.8.0 includes this preview.** There is no newer test build on the regular feed. [Read the account risk notice](../README.md) before installing any version.

## Get the update

- **Moving to Official** · Save your drawing. Use the [regular repository](../README.md#install-in-dalamud), turn off **Receive plugin testing versions** in `/xlplugins` and update to **0.2.8.0**.
- **Continuing to test** · The [separate testing feed](pluginmaster.json) still serves **0.2.7.14**. The regular repository can offer previews again once a test build is newer than Official.

Keep one copy enabled. Settings carry over on the same character and PC. Reloading ends the current sync session and clears temporary marks.

[Face Sync](#face-sync) · [Changing areas](#taking-stamps-into-a-venue) · [Converter](#face-and-body-converter) · [Diagnostics](#diagnostics)

## What changed in 0.2.7.14

- **Custom face textures.** Sharpie can now paint and convert supported faces with extra identifiers in texture names. If you saw `FACE-BIND-003` or `FACE-BIND-008`, keep the original sculpt enabled, disable any previous Sharpie face conversion and wait for the redraw. Try a small cheek stamp and a fresh scan. Check [Diagnostics](#diagnostics) for **base verified**.
- **[Face and body converter](#face-and-body-converter).** New PMPs use subfolders so Penumbra’s advanced editor can find the models, materials and textures. You can keep using existing conversions.

**Previously saw “invalid mip” during a face or body scan?** Try the [converter](#face-and-body-converter) again with your usual mods enabled. Recovery is automatic. For one-sided stamps on a mirrored model, you still need to save the PMP, enable it in Penumbra and redraw. If your existing conversion works, you can keep it.

## Face Sync

In **Draw**, pick your target, choose **Stamp** and aim. Sharpie automatically checks both the face and the body. The primary face material can include the lips. A stroke across the jaw and neck uses one of the 13 spots, even when it touches two textures. **Undo last stamp** removes both parts together.

**Access → Face Sync** starts on. Sharpie saves changes for the current character on this PC. Testing 0.2.7.7 only kept this switch for the current connection, so there is no old switch value to carry over. Your choice to connect, your audience and your painting permissions still apply.

| Where you aim | What happens |
| --- | --- |
| Your character | You can stamp your face and body offline. With sync enabled, body stamps follow your audience settings. A new stamp touching your face stays entirely local when Face Sync is off or unavailable. |
| A linked friend | With compatible clients and Face Sync on at both ends, you can paint their face and body. **Ask first** still requires permission to aim, followed by review of the stamp. |
| A friend without face support | Studio limits placement to the body and explains why. Body stamps still follow the usual rules. |
| An imported or mixed drawing | It stays on your character and on this PC in Sharpie. |

If access changes while you aim, start placement again. Turning Face Sync on does not send earlier private stamps. Turning it off stops new face sharing. Use **Marks** to remove previously shared stamps. **Show artwork on other players** separately controls what you see.

### Who can see a face stamp?

Your audience settings determine who may see stamps on you. Sharpie sends the projected ink and a short layout code. Models, skin, makeup and conversion packages stay on your PC in Sharpie. A viewer can see a converted face stamp when their loaded layout matches, even if local file names differ.

If one person sees the original face and another sees a conversion, Sharpie hides the affected stamp, including any connected body piece, until the layout matches. A different layout on the wearer can cancel a pending placement. Unrelated body stamps can still show. For a mirrored face, use **Convert & Export → Converter** to make a reusable layout for one-sided stamps. Import and enable the PMP in Penumbra and redraw once. Stamping and viewing artwork do not trigger a Penumbra redraw.

## Taking stamps into a venue

When you teleport or enter housing, Sharpie releases the old textures and holds your own artwork and approved incoming stamps in memory. Once the same character returns, it checks the new skin and restores compatible stamps. The original countdown keeps running during loading. A received stamp with 35 minutes left before a one-minute load has about 34 minutes left afterward. Locks stay in place. Unfinished placements, pending requests and unused one-time permissions end when links drop.

Sharpie checks nearby links again. A newly eligible viewer can receive the approved artwork from the wearer. **New viewers while I’m away** still requires the artist’s permission. Removed, withdrawn and expired marks stay gone.

The wearer must stay connected to retain received stamps. Logging out, switching character, unloading Sharpie or losing sync ends that session. If Sharpie cannot verify the returning character within two minutes, it clears the suspended session. Nothing is written to disk for travel.

## When stamps show on both sides

Select your own character in **Draw** and aim at a cheek, shoulder, hand, leg or foot. Some models use the same texture pixels on both sides. Sharpie checks the area under the cursor in the background and remembers the result for that model and material.

| Below the placement controls | What you can do |
| --- | --- |
| **This face may mirror stamps** | Choose **Convert face** to open the face converter. |
| **Torso**, **Hands**, **Legs** or **Feet** may mirror stamps | Choose **Convert body** to open the body converter with that piece selected. |
| **Sharpie layout active** in green | Stamp normally. To keep selected marks, use **Convert & Export → Skin copy** and keep the conversion enabled underneath it. |
| **Naturally asymmetric** | The check found no shared samples between sides. Try a small letter on one side. |
| **One-sided stamps** | Open **Face converter** or **Body converter** to check manually. The general body shortcut selects **All equipped skin**. |

The tip follows the surface you aim at. Move back to Draw to click the shortcut. A shortcut stops placement and opens the converter. Your drawing stays on the canvas. You choose when to scan, save and install. If you like mirrored stamps, choose **Dismiss** to hide the tip for that piece until your target or drawn appearance changes.

The quick check estimates overlap on the visible model. Some custom materials or hidden areas may give no hint. Use a manual scan if you still see a duplicate. The converter checks all detail levels and maps before offering a package.

## Face and body converter

New **Face** and **Body** converter PMPs keep `meta.json` at the top and place the model, material and texture files in `chara/` subfolders. This lets Penumbra’s advanced editor index them. The model and material follow their active game paths. The converted textures use private names under the skin’s texture folder. Pieces sharing a converted skin can share one set of maps.

Existing conversions still work. To browse an older conversion in the editor, disable it, let the original mods redraw, then scan and import a fresh PMP. Keep only one conversion active for the same area. Moving files by hand can break the redirects.

Sharpie recognizes face textures with identifiers after the map role, such as `_fac_base_12ab34.tex`, `_fac_norm_97cd.tex` and `_fac_mask_v2.tex`. Leave the original files and names in place. Sharpie verifies the primary skin material and matches the declared color map to the live texture. Conflicting sampler assignments still stop the operation. The converter needs one base, one normal and one mask.

Testing 0.2.7.14 can make a reusable asymmetric face or body mod from supported mirrored models. Sharpie does the UV and texture work. You decide whether to enable the result in Penumbra.

| In Convert & Export | What it saves |
| --- | --- |
| **UV Artwork** | Your own ink on a transparent PNG |
| **Skin copy** | Your skin with selected, permitted stamps baked into a PMP |
| **Converter** | A private PMP with a remapped model, material and textures, without any Sharpie marks |

1. **Scan.** Choose **My character**. Keep your usual mods enabled. Choose **Convert & Export → Converter → Face** or **Body**. For a body, wear the pieces you want to convert. Choose all equipped skin or one piece such as the torso. Click **Scan my face** or **Scan my body**.
2. **Save.** Check which parts are ready and which have no significant mirrored overlap. Save the new `.pmp` within three minutes. A changed outfit, redraw or collection change may require a fresh scan. Closing the window or leaving the converter cancels pending work.
3. **Enable.** Click **Open layouts folder**. In Penumbra, import the PMP and enable it only for your personal collection. Keep the original mods enabled and give the conversion higher priority. Redraw once and wait for it to finish.
4. **Stamp.** Use **Draw** normally. Try different colors on opposite cheeks or shoulders. The new layout remains enabled when you remove your stamps. To go back, disable the conversion and redraw.

A face or body mod can leave an empty mesh with named parts after removing geometry. Sharpie keeps those records in place. It skips a mesh only if it has no vertices, indices or matching expression references and its buffer offsets are valid. Each listed part must belong only to that mesh, have zero indices and pass the offset checks. If an empty part points past the bone map, Sharpie leaves the reference untouched. Each converted detail level still needs a usable skin mesh.

In **Diagnostics**, `emptySkipped` counts the empty meshes left intact and `emptySubmeshes` counts their verified parts. `unusedBoneRanges` counts references beyond the bone map on those empty parts. If the scan says **Ready**, you can save the PMP. If a part still lists geometry, the report gives its mesh and part number, the record in the model’s submesh table and the index count. A stopped scan leaves the original files untouched.

**Recovered at full resolution** means the face or body copy kept the full-size image. Some smaller versions of the base color, normal or mask texture were missing, incomplete or had invalid offsets. Sharpie keeps the consecutive usable levels before the first problem on each map. It copies only whole pixels and compression blocks. If the scan says **Ready**, you can save the PMP. Check the shading when you zoom out. An unreadable full-size image, invalid header or ambiguous material still stops preparation. Original files stay untouched.

To convert both areas, make one PMP per area. Each body package is specific to the equipment models included in the scan. Changing outfits can bring back a mirrored layout. Disable an earlier conversion before regenerating it for a different sculpt, skin or model. If a piece is unsupported, select another piece and retry. Open **Diagnostics** at the bottom of the window to review both scan reports.

**Personal use only.** The package includes copies of game or mod resources. Use only assets you have permission to copy. Keep it private. Sharpie saves it locally under `%LOCALAPPDATA%\Sharpie Studio\Exports\Layouts`. Sharpie does not install the package, change a collection, force a redraw or upload the converted assets. Other sync plugins may share installed files. A viewer using a different body layout may see different stamp placement.

## Diagnostics

Open **Diagnostics** at the bottom of **Draw** or **Convert & Export**. The window stays centered while you scroll through the report. **Refresh** takes a new snapshot. **Copy full report** puts the whole snapshot on the clipboard, including lines outside the visible area.

After enabling a conversion in Penumbra and redrawing, refresh the report. Under **Your character**, look for **Sharpie layout** beside the face number or body piece you converted. Saving a PMP alone leaves the original layout active.

The report includes the target type, any placement restrictions, the last aimed surface, Face Sync, counts retained after travel, current mark counts, recent placements and the latest converter scans. It includes race, sex and face number when available. Sharpie excludes names, paths, keys, layout identifiers and artwork and does not upload the report.

- **Compatibility summary** shows whether Sharpie found one usable face material and any body skin on your current character. A verified material still needs a usable mesh. A converter scan checks the model and all three maps.
- **Current face materials** lists each loaded section, the shader category, texture count, binding and any rejection. The usual primary material ends in `_fac_a.mtrl`. Custom names need additional evidence from the active skin, base texture and model. Eye, teeth and accessory labels are hints.
- **Tagged face maps** indicates that Sharpie recognized an identifier after a face map’s role. Check the primary section for **base verified**. A missing resource or binding (`FACE-BIND-003`) can recover after loading. Conflicting assignments (`FACE-BIND-004`) and unrecognized declarations (`FACE-BIND-008`) need a closer look at the material. Use **Copy full report** to share the result without file names.
- **Recent failures** keeps the latest six unsuccessful actions in memory, newest first. A later successful stamp leaves these codes available. Compare the code under **Last face scan** with the current materials after a redraw.
- **Target at click** shows the selected surface, whether the cursor crossed any projected face triangles, how many face samples got ink and whether a face texture was applied. Sharpie can detect some texture replacements and reattachments while a mark is active. It cannot confirm the pixels you see in game.
- **Draw changes** are sampled twice a second while Studio is open and checked during conversion. Model, material or texture changes can occur together. Face scans and saves retry missing model or texture data up to five times over about two seconds. A changed scan still requires a rescan. Competing face materials and conflicting samplers block conversion.

- **Own layout check** describes the last surface you checked on yourself. Mirrored means that both sides share texture space. Converted means a Sharpie layout is active. Naturally asymmetric means the check found no shared samples. Unknown includes incomplete checks and ambiguous overlap.
- **Last incoming layout check** describes the last comparison for a synced face mark. Matching means the face layouts agree. Both can still be mirrored. The active texture counts use the plugin’s recorded state. A retained mark may be waiting for a texture, a link, a free slot or a redraw.
- **Last face scan** and **Last body scan** keep separate snapshots. A warning appears alongside its technical reason. A redraw can make the snapshot stale even if you kept the same mods. Rescan the original if you need a fresh check.
- **Scan details** include the source category, material section, first 16 matching mesh indices, geometry, expression and stream counts, UV overlap samples and skipped empty sections. **Mesh materials** maps the first 24 mesh indices to material slots. **Mesh coverage** counts empty meshes, declared UV channels and bone tables across the model. A stopped scan shows the failing check and the stages reached. Texture sizes, formats and usable levels appear only for maps the converter read. Pieces sharing maps refer to the first converted copy.
- **Timing** shows the longest measured stamp or conversion stage. The stamp calculation separates texture reads and projection from the remaining worker time. A large frame gap can include unrelated game activity.

With automatic targeting, `faceUV` and `bodyUV` show separate dimensions and coordinate ranges. They can include nearby triangles hidden behind the selected area. `face=1` means ink reached a face sheet. In converter reports, `border=U`, `V` or `UV` identifies the padded axes. A result of `normalMips=1/11 invalidMip=1` means the full-size normal was retained and its first smaller level was invalid.

In a converter report, `baseMips`, `normalMips` and `maskMips` count the levels kept out of the number declared by the source texture. The index in `invalidMip` starts at zero for the full-size image. For example, `baseMips=7/10 invalidMip=8` can appear on a 256×512 BC7 map. The first seven levels fit both halves of the new layout. Level 7 is already too narrow to copy as whole compression blocks, and level 8 (1×2) failed validation. Each texture is checked independently.

For a slow first stamp, compare `pending` (time before placement starts), `rebuildWait` (whether an existing rebuild was in progress), `queue` (time waiting for the worker to start), `worker` (includes loading and projection), `handoff` (time before the game picks up the result) and `apply` (commit). If an operation is still queued after 250 ms, Sharpie can start it on a backup thread. `backup=1` means that thread claimed the work. An operation already running continues without a second attempt.

## What to report

If you retry a failed scan, check whether it reaches **Ready** and whether the shading changes as you zoom out. Include the last face or body scan from **Diagnostics** if you report a problem.

Try a body mark, a letter on one cheek and a line across the jaw and neck. Check that one undo removes the whole line. With a friend, note the remaining time on an approved mark, enter a venue and check **Marks** again after the redraw. Look for duplicates, missing ink or a restarted timer. Try withdrawing a separate mark while the wearer loads.

If something disappears, compare the counts retained on return with the current counts in **Diagnostics**. Include both client versions and whether the wearer stayed connected. A retained stamp may be hidden until a compatible skin loads.

[Report a problem](https://github.com/mendeko/Sharpie-Test/issues/new) with the steps, the expected result and what each person saw. Review the diagnostics before posting. Keep personal files, PMPs, artwork, names and full logs private.

## Downloads

**Testing 0.2.7.14** · [Plugin ZIP](SharpieStudio-0.2.7.14-dist.zip) · [Matching source](SharpieStudio-0.2.7.14-source.zip) · [Checksums](SHA256SUMS)

The source ZIP includes the guide, tests and build instructions. To return to Official, use the regular repository, turn off **Receive plugin testing versions** and check the installed version in `/xlplugins`.

**Sharpie Studio © 2026 Mendeko** · [GNU AGPLv3](../LICENSE)
