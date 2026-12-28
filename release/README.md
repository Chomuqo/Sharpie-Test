# Sharpie Studio 0.2.7.0

**Sharpie Studio © 2026 Mendeko** · [GNU AGPLv3](../LICENSE) · [Release notice](../NOTICE.md)

## What’s new in 0.2.7.0

**Updating from Official 0.2.6.0?** Save your drawing before updating. Type `/sharpie` to review privacy once per character. You can stay offline immediately. If you already chose on Testing 0.2.6.7, that choice carries over on the same PC and profile. Saved rules, designs and the device key remain in place.

**Skin compatibility.** Sharpie reads more vanilla and modded skin textures and handles repeating texture coordinates. It separates hair from skin when placing stamps and preserves skin color on female Hrothgar. Stamp preparation runs in the background. When a body change makes a mark incompatible, look in **Marks** for its status.

**Removing marks during a redraw.** If a friend’s mark is removed while your character reloads, your remaining marks can reappear once the correct skin is ready. Sharpie groups cleanup for several departing artists on the same character. It also reuses recently read textures more effectively and needs less temporary memory for direct BC7 reads.

**Open and Settings in Dalamud.** Expand **Sharpie Studio** in `/xlplugins` while in game. **Open** always takes you to **Draw**, even if you closed Studio on another tab. **Settings** takes you to the top of **Access** for Privacy Mode, permissions, sharing and alerts. Both buttons expand a collapsed window. Settings stops active stamp placement and keeps your drawing. If you still need to review privacy, that prompt appears first.

## Skin and stamp behavior

**Female Hrothgar skin.** To prevent the area around stamps from turning black on Rue+ and similar setups, Sharpie keeps color in pixels whose alpha channel is used for material data. It reads BC7 skins directly, including when the original texture has to come from the game’s graphics memory.

**Skin Copy.** Preview follows the active character’s texture redirects and checks installed mod files before reading them. Display-only textures stay out of the export. A missing or unverified file can still prevent a preview.

**Changing bodies.** Your header follows the drawn character when that information is available. If Sharpie detects a change in the body or skin mapping, affected marks stay listed in **Marks** as **Hidden on this body** or **Partly hidden**. Return to the original appearance to see eligible ink again. You can remove hidden marks and any timer keeps running. A redraw does not send another stamp.

**Limits.** These checks use the drawn model, declared skin texture, material variant and sampler settings. A compatible replacement can sometimes hide a mark. Two different layouts can also look identical to these checks. A received mark is associated with the first body on which this client successfully displays it. Different Penumbra collections can still show different results. Sharpie does not convert stamps between body layouts. Some vanilla bodies, including Lalafell, use the same texture coordinates on both sides. A stamp can appear mirrored there. The body model and its mapping stay unchanged.

**Large textures.** Sharpie prepares the stamp in the background and limits temporary ink storage to the affected area where possible. It still needs to read and upload the skin. Wait for confirmation between clicks.

**Troubleshooting.** After a placement attempt, use **Draw → Copy details** at the bottom of the window. The one-line report includes the version, placement stage, texture dimensions, coordinate ranges, how the sampler was identified, the pixel source, skipped hair sections, sample counts, input mode and timings. Copying puts it on your clipboard. Sharpie does not send it. No character names, file paths, keys or artwork are included.

**Who should update?** Each PC renders its own view of a stamp. Update the artist, wearer and viewers for the same fixes. Reloading the plugin ends the current session and clears temporary stamps.

**Checking the update.** On a female Hrothgar, start with no marks. Place a small L on the chest or forearm and compare the skin outside the mark to its original appearance. Add a second mark, check **Export → Preview my copy**, then remove both marks. If the skin changes color or the preview fails, copy the details after the next stamp. `pixels=file-bc7` means Sharpie read a local BC7 file. `pixels=direct-bc7` means it used a direct copy of the active texture for display.

**Try it with a friend.** Place a stamp with permission, wait for acceptance and have the artist leave the area. Keep the wearer connected in the same zone. When the artist comes back, let the character finish loading. Check that the stamp stays visible, appears once under **Marks** and has its original time left. Remove it and check that it stays gone after another redraw.

**Come back to your stamp.** Once you and the wearer link again, Sharpie automatically restores your approved stamp with its original time remaining. You can remove it under **Marks**. Coming back 40 minutes after approval leaves 1 hour and 20 minutes. Seeing your old stamp gives you no new painting or sampling permission.

**New viewers while I’m away** starts off. Artists can turn it on under **Access → Sharing** before stamping. This lets the wearer’s eligible pairs see that stamp after the artist leaves, even without a link to the artist. **Private**, **Selected players**, blocks and the viewer’s display preferences still apply. Artists can end that extra access by switching the option off while connected. Turning it on applies only to future stamps.

**How resync works.** Sharpie keeps the original shared artwork in memory on the wearer’s PC. When a returning artist or eligible viewer needs it, the wearer’s plugin resends it through the sync service. The service checks the original artwork fingerprint, permissions and deadline before forwarding. It saves verification records without saving stamp images. New viewers can increase the wearer’s upload traffic. Closing Studio keeps sync running.

**Drive-by stamps.** An approved stamp can stay on you for up to two hours from approval, even when the artist leaves, teleports or logs out. A friend with **Always allow** can leave a stamp while you’re AFK. **Ask first** still requires you to review their work while you’re linked. The artist should wait for acceptance before leaving.

**Marks** shows the artist and time left for received stamps. Use **Remove** or **Block artist** to clear a stamp while the artist is away. As the artist, you can use **Withdraw my stamps on others** while connected, even after returning from a different area. This clears all your pending and approved stamps on other players in the sync service. It leaves self-stamps and exported copies alone.

**Privacy Mode** is the large shield switch at the top right of **Access**. Open `/sharpie` to review privacy the first time you use this version of the notice on a character. Your existing rules, designs and connection key carry over. Check your settings before enabling sync. New characters start with **All eligible pairs** for visibility and **Ask first** for painting.

## Artwork and stamps

**Official stamp previews.** Sharpie reads the verified PNG directly, retries a temporary load failure once and checks for visible ink before enabling **Add layer**. Use **Library → Official stamps → Reload** to rebuild a preview, or **Retry** after an error. Remove any old blank layer and add the stamp again. Reloading the preview leaves your drawing alone.

**Private imports.** Open **Import** and read the local-use notice. Select **I agree** to continue or **Cancel** to return to Draw. You can review the notice in Import. Sharpie remembers this choice on this PC separately from online consent.

Imported PNG, JPEG and supported WebP files stay on your character in this build. You can edit, save and export eligible artwork. You cannot stamp an import on another player or share it through Sharpie, even with permission. The same applies to tiny images, hidden layers, mixed drawings, flattened copies and older saves whose origin is unknown. Look for **Local only**. If a friend is selected, press **Select my character**.

**Start sharing again.** Delete each private layer in Draw. Hiding, erasing or clearing a layer keeps its private status because undo could restore the image. Deleting the last remaining private layer leaves a fresh sketch. A flattened private save cannot be separated into its original layers. Save your work before deleting layers.

**Library.** Choose **My artwork**, **Official stamps** or **Favorites**. Use **Recent** for the last eight personal designs saved or opened during this session. Personal drawings can be renamed, favorited, moved into folders and searched. INK2 files require 0.2.5.0 or later. Old INK1 files still open as local only. Back up your Designs folder before switching clients.

**Sharpie Originals.** Connect once, open **Library → Official stamps**, then choose **Add layer** beside **RAWR! Hands Off My Man!** by Mendeko in Expressions (SO-0001). The credit appears in the Library. Only the artwork goes on the character. Normal consent applies. Adding any imported image makes the whole design private. Saved copies and edits are personal artwork.

While connected, Sharpie fetches catalog images automatically from a dedicated Cloudflare host. The host sees ordinary network metadata including your IP address. No character identifier or key accompanies the request. Sharpie checks the file size and SHA-256 before opening each image. Verified cached artwork works offline. If the download fails, reconnect and use **Retry** in the Library.

The sync service delivers eligible projected artwork. Sharpie applies import restrictions on this PC. Separate exports, other plugins, modified clients and older releases are outside these controls.

## Install or update

1. Save your drawing in **Library** and back up your Designs folder. In `/xlsettings`, go to **Experimental → Custom Plugin Repositories**. Add the following address if it is not already listed and save.

   ```text
   https://raw.githubusercontent.com/mendeko/Sharpie-Test/main/pluginmaster.json
   ```

2. In `/xlplugins`, install or update **Sharpie Studio** by **Mendeko**. To stay on Official, turn off **Receive plugin testing versions**. If you previously used the separate testing feed, switch to the regular address above. Keep one copy enabled.
3. Once your character is in the world, type `/sharpie` and check the title for **0.2.7.0**. Use the arrow beside **X** to collapse the window. You can continue placing a stamp while collapsed. Press **Esc** while aiming in the game world to stop.

Studio starts closed. Type `/sharpie` to return to your last tab with your last layout, collapsed or expanded. Type it again or click **X** to close. Studio hides during area changes. Logging out or reloading the plugin closes it until you open it again.

## First time in Studio

Open `/sharpie` to choose **Stay offline** or **Enable sync**. You can draw, import images and stamp yourself offline immediately. **Privacy & sharing details** explains how pairing works and what sync sends.

The first time you go online with this notice, **Enable sync** unlocks after 30 seconds of visible review. You must click it to connect. If you start offline, turning off **Access → Privacy Mode** brings up the same countdown.

Official 0.2.7.0 and Testing 0.2.6.7 share the same notice. A choice from Official 0.2.6.0 needs a new review. Closing the notice without choosing keeps you offline and brings it back next time you open Studio. After you choose, Sharpie remembers your decision for this character and privacy revision on this PC. Use **Access → Review privacy choices** to see it again. Switching to a version with another privacy revision can prompt you again.

### Player-created artwork

Online, you may see explicit, offensive, hateful or disturbing images. Sharpie Studio does not review artwork before it appears. Please respect other players. You can block a player in **Access**.

**Access → What I see → Show artwork on other players** starts on. Turn it off to hide other players’ shared artwork, including their self-stamps. Sharpie clears these marks from your view and asks the service to stop sending them. Turning it back on requires fresh eligibility to see shared stamps again.

### Who can see stamps on me?

In **Access**, the wearer chooses the audience for approved stamps on their character. The wearer keeps approved stamps while their session lasts, up to the time limit. The artist’s local preview can disappear when they leave.

- **All eligible pairs** lets nearby linked players see self-stamps. While the artist is present, new viewers must be linked to both of you while you’re linked to each other. Blocks and the viewer’s own display preference still apply.
- **Selected players** opens **Choose viewers** below the buttons. Check the players you want to include. The same pairing rules apply. You can uncheck a saved player while they’re away.
- **Private** limits a shared stamp to you and its artist. Your own self-stamps stay on this PC. This differs from **Privacy Mode**, which disconnects sync entirely.

When the artist leaves, existing viewers can keep seeing the stamp. They must stay connected, linked to the wearer and allowed by the wearer’s settings. New viewers need the artist’s **New viewers while I’m away** permission. If the artist returns, anyone added through this option needs an ordinary link to the artist to continue viewing.

With the option on, Sharpie sends temporary codes for your blocked players to the sync service. The service uses these codes to exclude blocked viewers while you’re away. The option pauses if you have over 128 blocked players. Eligible viewers receive the artist’s matching code and stamp reference so their plugin can check local blocks before requesting artwork. The service never needs your character name or an image from your personal Library for that check.

Changes can affect existing shared marks immediately. Previously private self-stamps are never replayed. Imports always stay private. Choosing a viewer grants no permission to paint.

Official 0.2.7.0, Official 0.2.6.0 and Testing 0.2.6.7 share the same sync service. Official 0.2.4.0 used a separate service. If a friend is missing, compare version numbers and check that both players enabled sync.

## UV Artwork Export

1. Place a stamp on yourself. Under **Marks → You → By You**, click **Export PNG** beside it. You can also open **Export → UV Artwork** and select your stamps.
2. Choose **Mapped PNG** for the transparent layer at its original position and texture dimensions. The placement can look split where it wraps around the body. Lay the PNG over a matching UV layout without cropping, scaling or flipping it.
3. Select more stamps to combine them in the order you painted them. Each affected texture sheet gets its own file, such as `Body.png` or `Legs.png`. Use **Next sheet** to check the previews. The checkerboard shows transparency.
4. For a single stamp, **Original PNG** gives you the visible 384 × 384 artwork as stamped, including Shade boost and before wrapping. This is the Studio canvas. To keep a larger imported source, keep the original image file.
5. Save and click **Open saved PNG folder**. Each save creates a new folder under `%LOCALAPPDATA%\Sharpie Studio\Exports\Artwork`.

PNG export works offline. It uses your current self-stamps and never adds the paper, underlying skin or other artists’ marks. Save while the mark is still present. A saved PNG stays on disk when you remove the stamp. The existing **Skin copy · PMP** option has separate permissions.

## Photo and shading tools

- **Import** shows the file limits, original dimensions and file size. The file picker has a wider scrollbar and larger rows. Choose a PNG, JPEG or supported WebP up to 24 MiB, 25 megapixels and 8192 pixels per side.
- For shareable drawings only, **Draw** shows an estimated maximum stamp size when you aim at skin. Until Studio knows the texture dimensions, it uses a labeled 4K estimate. The final result depends on detail, zoom, seams and placement. **Fit to share** changes the size of the next stamp. It leaves the canvas alone.
- An eligible stamp that exceeds the sharing limit triggers a warning under **Stamp** and a chat notice unless muted. Self stamps stay local. On another player, Sharpie removes the preview. Try the suggested size and place a new stamp. Ask again if the last placement used a one-time permission.
- **Allow softer copy** starts off and is available only for shareable artwork. Turn it on to keep a large placement if you accept less detail on the receiving screen. Sharpie tries lossless compression first and only fits the shared copy when needed. The local stamp and drawing keep their resolution. Very large placements can still exceed the safety limits.
- **Shade boost** starts at zero. Raise it to strengthen midtone contrast in the preview and new stamps. The Library saves your original ink. Layers now blend with more precision before rounding. Lighting and materials still affect color in game.
- **Marks** gives each stamp its own border. Hover over one of your new marks for the full design. Received marks show the projected ink. The extra preview stays local.

## Quick start

1. Open `/sharpie` and select **Draw**.
2. **Painting target** lets you choose yourself or a nearby player linked through PlayerSync or Lightless. A game target must meet the same rules. With **Ask first**, use **Ask to paint** before aiming or sampling Skin tone. A mint dot means both clients reported the pairing in Sharpie. It does not guarantee permission or successful delivery.
3. Hover over **Brush size** or drag the slider to preview the brush in the middle of the canvas. The turquoise ring shows the brush edge. The pink ring shows the eraser. Move back to the drawing to preview the size at your pointer. Scroll over the canvas to adjust it there. Draw with the left mouse button and erase with the right. Choose a swatch from **Basic colors** below the canvas. Click **Advanced colors** halfway down the right edge to slide out the full palette. Click the same tab to tuck everything away and keep your ink. Click or drag on the wheel to pick a color. You can also type a six-digit hex color, edit RGB and adjust saturation, brightness and opacity. Click the live swatch to copy its hex code. Use **+** to save a favorite and right-click a saved color to remove it. Favorites keep opacity on this PC. Recent shows up to six inks used this session.
4. Use **Paper** to change the background. Skin tone estimates the active diffuse texture before lighting. The background and hints stay out of the stamp. **Import** adds PNG, JPEG or supported WebP images as private layers. Use **Library** to save the visible artwork as a flattened design before unloading. Up to eight drawing layers fit on a 384 × 384 canvas.
5. Use **Stamp placement** to line up new stamps with the body. **Auto** clears manual adjustments. Dragging the alignment slider switches to **Manual**. Choosing another character restores **Auto**. Set the stamp size and rotation separately, then press **Stamp**. The mint line marks the top of your design. Click visible skin to place it. Shift inspects the projected mesh. Right-click off the UI or press Escape while aiming to finish. The header shows whose body you are viewing. Your stamps fill turquoise drops and other players’ stamps fill pink ones. Both count toward the same 13 spots.

New stamps include the seam padding and edge smoothing from 0.2.2.8 and performance changes from 0.2.2.7. Remove and place a picture again to apply the edge changes to an existing mark.

## Placement controls

In **Draw → Controls**, click the binding beside an action. Press a key, click the middle or a side mouse button, or scroll the wheel. You can hold Alt, Ctrl or Shift while doing this. Press **Esc** to cancel or right-click a binding to clear it.

| Action | Default |
| --- | --- |
| Shrink or enlarge | `[` or `]` |
| Rotate | `,` or `.` |
| Resize with the wheel | Alt + wheel |
| Rotate with the wheel | Ctrl + wheel |
| Rotate by 1° | Ctrl + Shift + wheel |
| Inspect the mesh | Hold Shift |

The **Shortcuts** switch at the top and the smaller one in **Draw → Controls** share one saved setting. It starts on. Switch it off to use the size and rotation sliders while keeping your bindings. Left-click still stamps and right-click or Esc still finishes.

While you aim in the game world, Studio tries to reserve your placement clicks and exact shortcuts. Unassigned inputs, including ordinary scrolling with the default bindings, pass through. Text entry, UI interaction and focus loss pause the override. FFXIV and plugins that read inputs independently may still react. Studio leaves other plugins’ settings alone.

## Requests and marks

Choose your painting rule under **Access → Who can paint me?**. Ask first requires permission to aim and sample skin tone, followed by approval of the resulting stamp. Everyone allows both automatically, subject to individual rules. Approved only shows marks from allowed artists and still prompts for individual Ask rules. Nobody removes incoming shared stamps and pauses individual paint permissions without deleting the rules.

Choose someone at the top to give them a rule. **Individual permissions** lists saved rules even when the player leaves, with a separate label for temporary decisions. Choose **Always block** to end the link, stop viewing their marks and stop sending yours to them. **Use default** clears their individual rules and applies the current default, which may allow them. **End session rule** restores any saved setting. Temporary choices end when you log out, change characters, turn on Privacy Mode or reload the plugin.

Saved rule names and home worlds stay on your PC. An older rule may show a short ID until you see the player again in Access.

An initial request contains no art. Allow one placement to permit aiming and local sampling for up to two minutes. Use **Revoke access** to cancel an unused grant. Session or permanent grants enable aiming, local sampling and automatic acceptance for that player. A request can be declined or reviewed later in Access while still linked.

If a stamp stays in **Marks** but disappears from the skin, let the redraw finish. Sharpie waits for the matching body part and avoids skin textures shared with another character. If the stamp disappears from **Marks** too, check the time left, connection and **Access** settings. A cache warning means the receiving plugin ran out of space for artwork. Remove an old mark or wait for space, then try the same picture again. A session block lasts until you end the rule or leave the session. Each placement is a new request. Changing pixels is unnecessary.

**Request alerts** has eight sounds with a louder maximum and finer control at low volume. Your saved volume stays the same. Start with the volume low and use **Listen** to compare Water drop, Glass bell, Double tap, Soft ping, Quill sweep, Ink bubbles, Star glint and Page turn. The selected sound and volume are saved per character. Mute all alerts silences sounds and suppresses automatic windows.

**Marks → Clear all** removes stamps on your body from every artist. Review the count and confirm. **Include locked marks** starts unchecked. Pending requests, new arrivals while you confirm, and marks on other players stay in place. Other viewers lose the shared marks you remove.

**Marks** puts you first, followed by the selected player and other nearby marked characters. Expand a row to see artists and stamps. You can lock and remove marks on yourself and your own marks on others. Locks help prevent accidental removal during the current scene. A lock cannot prevent expiry, blocking or withdrawal by the artist. Declined or removed incoming marks remain hidden by artist and stamp fingerprint on this PC, up to 2,048 entries. A new placement can have a different identity.

## Personal skin copies

For someone else's stamp, the artist must enable **Let others keep new marks** before placing it. Select yourself and choose marks under **Export → Skin copy · PMP**. Preview the affected textures and save a new numbered PMP. **Open exports folder** opens `%LOCALAPPDATA%\Sharpie Studio\Exports`. Studio leaves the original and prior copies untouched. Only supported game textures and verified installed Penumbra skins for your own character are eligible. Sync caches and other players’ skins are excluded.

Each PMP contains a full personal diffuse texture. Use art and skins you have permission to use. Keep the package private. Import it as a new mod into your personal Penumbra collection. Leave your base skin enabled and give the copy higher priority. Clear live stamps to avoid double application. Check what your other plugins sync before enabling it. Disable the copy to return to the base skin.

## Privacy & data handling

Sharpie uses your character’s name and home world to create a matching code on your PC. Your permissions are saved on this PC.

When you connect, Sharpie sends your matching code, a connection key, pairing and permission details, and stamp artwork over an encrypted connection. Pairing uses temporary codes for nearby PlayerSync or Lightless pairs, including those who may not use Sharpie. Only mutual matches see each other online through Sharpie. Skin textures and sampled tones stay on your PC. Imported and mixed drawings remain local in this release.

**Your connection.** Cloudflare sees the public IP address of your connection when you sync or download official stamps. Sharpie uses this address to limit repeated attempts to connect. It does not share your IP address with other players. Official stamp downloads omit your character code and connection key.

| Action | Time available |
| --- | --- |
| Place one stamp after one-time permission | Up to 2 minutes |
| Review a pending stamp | Up to 15 minutes from placement |
| Share an approved stamp | Up to 2 hours from approval |

**Before approval**, losing the pair link cancels pending access and stamp requests.

**After approval**, the timer keeps running when the artist walks away, teleports, switches to Privacy Mode or logs out. The artist leaving never restarts the timer. Sharpie keeps received artwork in memory and sends the original approved copy again only when needed for an authorized view. Nothing is automatically added to your Library.

**To clear it early**, use **Remove** or **Block artist** in Marks. Changing paint permissions can also remove stamps. When the wearer’s sync session ends, received stamps clear. This includes going offline, logging out, reloading the plugin, changing zones or losing the connection. PlayerSync and Lightless report nearby pairs, so Sharpie cannot distinguish walking away from unpairing there. Use Sharpie’s own removal or block controls. Previously exported copies stay on disk.

With **Ask first**, you approve aiming and local skin tone sampling before anyone can paint you. You then review the finished stamp. Choose who can see approved stamps separately under **Access → Who can see stamps on me?** New characters start with **All eligible pairs**.

**You're in control**

- Closing Sharpie Studio leaves sync running if you enabled it.
- Turn on **Access → Privacy Mode** to stop sync and official stamp downloads. You can still draw offline. If you want your stamps off other players, withdraw them in Marks before disconnecting.
- To shut down Sharpie completely, disable **Sharpie Studio** in Dalamud with `/xlplugins`.

Choose **Access → Review privacy choices** to read the notice again. **Back** keeps your current choice.

<details>
<summary>Technical details</summary>

- **Matching.** Sharpie creates a repeatable code from your character’s name and home world. These codes are pseudonymous. Someone who knows both can recognize a matching code. Pairings come from the clients, and Sharpie cannot verify game account ownership.
- **Reconnecting.** Sharpie generates a random connection key for each character on your PC. Windows protects the saved key. The service keeps the matching code and a fingerprint of the key to recognize returning players. Neither has a scheduled expiry. Changing PCs or resetting plugin data can interrupt access.
- **Artwork.** Sharpie uses an encrypted WebSocket to send your viewing preference, cropped stamp artwork, placement and texture dimensions, approval decisions and permission to keep a mark. The sync service processes stamp images in transit for review and sharing. It stores a fingerprint of the approved packet, artist and wearer codes, viewer and permission details and the deadline to enforce changes and expiry. It never writes the shared stamp image to its database. For 24 hours after placement, it keeps the stamp code and the artist’s matching code to prevent duplicate submissions.
- **Nearby pairs.** Sharpie sends temporary codes for up to 64 nearby PlayerSync or Lightless pairs per update, including pairs who may not use Sharpie. The service keeps these codes with the active connection. Only reciprocal matches exchange permission settings. Blocking someone in Sharpie while online sends a connection-specific code so the service can revoke earlier deliveries.
- **Paint access.** An initial request under **Ask first** contains no artwork. The request and any one-time grant each expire within two minutes. One placement uses up the grant. The wearer then reviews the artwork. Session and permanent approvals allow aiming, local skin tone sampling and automatic acceptance.
- **Local rendering.** Sharpie reads locally available skin textures to display permitted marks. It can reuse decoded originals in memory on your computer for up to 20 seconds. The cache holds up to eight entries within 128 MiB and clears on a session reset. The **Skin tone** paper option samples a permitted target’s color for the drawing background. Skin texture pixels, the paper sample and local file paths stay out of the stamp. Other plugins handle their own data.
- **Saved copies.** Sharpie’s PMP exporter works on your own eligible skin. Keeping another artist’s stamp requires their permission. Only share pictures you have permission to use.

</details>

Each body holds up to 13 marks, including pending artwork. The sync service supports 128 connected characters and up to 64 nearby pair candidates per player. A stamp too large to share stays local on your own body. On another player’s body, Sharpie removes its preview.

## Build and verify

Use Bash with .NET SDK 10, NuGet package access or a populated cache, curl, sha256sum, zip and unzip. Set DALAMUD_HOME to an absolute directory containing matching Dalamud API 15 files, or the script will download and verify the pinned distribution. Run `bash build.sh` from the extracted folder. The out folder receives the compiled plugin, its manifest, license notices, a distribution ZIP and checksums. The packaged plugin uses a fixed revision of the quill icon. The installed plugin shows the /sharpie command in Dalamud’s command list.

The offline checks use generated test data and simulated events. No live sync calls are made. They check startup, installer buttons, command handling, loading screens, logout, placement, scaling, rotation, controls, texture sharing, redraw detection, body slot selection after a skin change, UV seams, resampling, image transforms, saved ink, permissions, request behavior, mark management, message encoding and TEX/PMP output. Live testing still needs FFXIV, Windows audio, actual pairing, the service and Penumbra. Try a rotated asymmetric mark on yourself first. Then test an incoming request with the main window closed, review a deferred request and try a new skin copy.

Back up your INK2 files before using versions older than 0.2.5.0. Those versions skip INK2 files and may have different import restrictions. See [LICENSE](../LICENSE) and [the release notice](../NOTICE.md) for redistribution information.
