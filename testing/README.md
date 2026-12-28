# Sharpie Studio · Testing 0.2.5.1

## What's new in testing

**Access** now separates who sees stamps on you, who can paint you and what you see on other players. New characters start with **All eligible pairs** for visibility and **Ask first** for painting. Existing characters keep their settings, including the old private default. Sync still requires your consent.

**How sharing works** in Access shows the time limits at a glance. Open **What data is shared?** for the connection details. The time limits are unchanged.

**Blank RAWR preview.** Sharpie now reads the verified PNG directly, retries a temporary load failure once and checks for visible ink before enabling **Add layer**. Use **Library → Official stamps → Reload** to rebuild a preview, or **Retry** after an error. Remove any old blank layer and add the stamp again. Reloading the preview leaves your drawing alone.

**Private imports.** Open **Import** and read the local-use notice. Select **I agree** to continue or **Cancel** to return to Draw. You can review the notice in Import. Sharpie remembers this choice on this PC separately from online consent.

Imported PNG, JPEG and supported WebP files stay on your character in this build. You can edit, save and export eligible artwork. You cannot stamp an import on another player or share it through Sharpie, even with permission. The same applies to tiny images, hidden layers, mixed drawings, flattened copies and older saves whose origin is unknown. Look for **Local only**. If a friend is selected, press **Select my character**.

**Start sharing again.** Delete each private layer in Draw. Hiding, erasing or clearing a layer keeps its private status because undo could restore the image. Deleting the last remaining private layer leaves a fresh sketch. A flattened private save cannot be separated into its original layers. Save your work before deleting layers.

**Library.** Choose **My artwork**, **Official stamps** or **Favorites**. Use **Recent** for the last eight personal designs saved or opened during this session. Personal drawings can be renamed, favorited, moved into folders and searched. INK2 files require 0.2.5.0 or later. Old INK1 files still open as local only. Back up your Designs folder before switching clients.

**Sharpie Originals.** Connect once, open **Library → Official stamps**, then choose **Add layer** beside **RAWR! Hands Off My Man!** by Mendeko in Expressions (SO-0001). The credit appears in the Library. Only the artwork goes on the character. Normal consent applies. Adding any imported image makes the whole design private. Saved copies and edits are personal artwork.

While connected, Sharpie fetches catalog images automatically from a dedicated Cloudflare host. The host sees ordinary network metadata including your IP address. No character identifier or key accompanies the request. Sharpie checks the file size and SHA-256 before opening each image. Verified cached artwork works offline. If the download fails, reconnect and use **Retry** in the Library.

The v4 relay sends eligible projected art using the existing format. Other clients may still share imported images. Local-only restrictions apply to the maintained 0.2.5.1 client. Separate exports, other plugins, modified clients and older releases are outside these controls.

## First time in Studio

Open `/sharpie` to choose **Stay offline** or **Enable sync**. You can draw, import images and stamp yourself offline immediately. **Privacy & sharing details** explains how pairing works and what sync sends.

The first time you go online, **Enable sync** unlocks after 30 seconds. Click it to connect. If you start offline, turning off **Access → Privacy Mode** brings up the same countdown.

Already chose on this character in 0.2.5.0? Your choice carries over. Open **Access → Review privacy choices** to see the new layout.

### Player-created artwork

Online, you may see explicit, offensive, hateful or disturbing images. Sharpie Studio does not review artwork before it appears. Please respect other players. You can block a player in **Access**.

**Access → What I see → Show artwork on other players** starts on. Turn it off to hide other players’ shared artwork, including their self-stamps. Sharpie clears these marks from your view and asks the service to stop sending them. Turn it back on to see eligible marks that are still active.

### Who can see stamps on me?

In **Access**, the wearer chooses the audience for approved stamps on their character. The artist and wearer can always see their shared stamp.

- **All eligible pairs** lets nearby linked players see self-stamps. For a friend’s stamp they must also be linked to the artist. Blocks and the viewer’s own display preference still apply.
- **Selected players** opens **Choose viewers** below the buttons. Check the players you want to include. The same pairing rules apply. You can uncheck a saved player while they’re away.
- **Private** limits a shared stamp to you and its artist. Your own self-stamps stay on this PC. This differs from **Privacy Mode**, which disconnects sync entirely.

Changes can affect existing shared marks immediately. Previously private self-stamps are never replayed. Imports always stay private. Choosing a viewer grants no permission to paint.

## Get the update

Save your current design in **Library** and back up your Designs folder. Use the [usual repository](../README.md#install-in-dalamud). Enable plugin testing in Dalamud. Right-click **Sharpie Studio** in `/xlplugins`, check **Receive plugin testing versions**, reopen the installer and update to **0.2.5.1**. Keep other copies disabled.

Testing 0.2.5.1 can sync with official 0.2.4.0 and testing 0.2.4.1 through 0.2.5.0. Your connection key and sharing settings carry over.

If you still have the old standalone **Sharpie Studio Testing** plugin, save your work, disable that copy and install **Sharpie Studio**. Use one repository entry. The original testing-only URL now offers the current testing package under its shared plugin name.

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

## Try it with a friend

Start with a clean canvas. In **Library → Official stamps**, use **Add layer** beside **RAWR! Hands Off My Man!** Check the transparent edges on yourself first.

1. Pair through PlayerSync or Lightless and choose a nearby linked player. A mint dot means you’re connected.
2. With **Ask first**, click **Ask to paint**. This sends a request without any art. The other player can decline, allow one placement or choose a longer permission.
3. Paint access includes aiming and local skin tone sampling. One placement expires within two minutes. After placement the wearer reviews the stamp. Session and permanent approvals also accept new artwork automatically.
4. In **Access**, have the wearer try **All eligible pairs**, **Selected players** and **Private**. Check what a third player sees when paired with both of you. Confirm that a viewer still needs permission to paint.
5. Try **Revoke access**, **Block**, removing an accepted mark, and switching to **Privacy Mode**. Check both screens. Close Studio before changing zones and verify no old approval follows you to a new player.

## Privacy & data handling

Sharpie uses your character’s name and home world to create a matching code on your PC. This helps Sharpie recognize you and remember your permissions.

When you connect, Sharpie sends your matching code, a connection key, pairing and permission details, and stamp artwork over an encrypted connection. Pairing uses temporary codes for nearby PlayerSync or Lightless pairs, including those who may not use Sharpie. Only mutual matches see each other online through Sharpie. Skin textures and sampled tones stay on your PC. Imported and mixed drawings stay on your PC in this testing build.

| Action | Time available |
| --- | --- |
| Place one stamp after one-time permission | Up to 2 minutes |
| Review a pending stamp | 15 minutes from placement |
| Share an approved stamp | Up to 2 hours from approval |

Sharing ends sooner if the artist or wearer disconnects or they unpair. Removing a mark leaves any separately saved copies intact.

With **Ask first**, you approve aiming and local skin tone sampling before anyone can paint you. You then review the finished stamp. Choose who can see approved stamps separately under **Access → Who can see stamps on me?** New characters start with **All eligible pairs**.

**You're in control**

- Closing Sharpie Studio leaves sync running if you enabled it.
- Turn on **Access → Privacy Mode** to disconnect and keep drawing offline.
- To shut down Sharpie completely, disable **Sharpie Studio** in Dalamud with `/xlplugins`.

Choose **Access → Review privacy choices** to read the notice again. **Back** keeps your current choice.

<details>
<summary>Technical details</summary>

- **Matching.** Sharpie creates a repeatable code from your character’s name and home world. These codes are pseudonymous. Someone who knows both can recognize a matching code. Pairings come from the clients, and Sharpie cannot verify game account ownership.
- **Reconnecting.** Sharpie generates a random connection key for each character on your PC. Windows protects the saved key. The service keeps the matching code and a fingerprint of the key so it can recognize returning players. Changing PCs or resetting plugin data can interrupt access.
- **Artwork.** Sharpie uses an encrypted WebSocket to send your viewing preference, cropped stamp artwork, placement and texture dimensions, approval decisions and permission to keep a mark. The service processes that data to deliver stamps. For 24 hours after placement, it keeps the stamp code and the artist’s matching code to prevent duplicate submissions.
- **Nearby pairs.** Sharpie sends temporary codes for up to 64 nearby PlayerSync or Lightless pairs per connection, including pairs who may not use Sharpie. The service keeps these codes with the active connection. Only reciprocal matches exchange permission settings and receive each other’s matching codes. Players no longer receive a directory of everyone online.
- **Paint access.** An initial request under **Ask first** contains no artwork. The request and any one-time grant each expire within two minutes. One placement uses up the grant. The wearer then reviews the artwork. Session and permanent approvals allow aiming, local skin tone sampling and automatic acceptance.
- **Local rendering.** Sharpie reads locally available skin textures to display permitted marks. The **Skin tone** paper option samples a permitted target’s color for the drawing background. Skin texture pixels, the paper sample and local file paths stay out of the stamp. Other plugins handle their own data.
- **Saved copies.** Sharpie’s PMP exporter works on your own eligible skin. Keeping another artist’s stamp requires their permission. Only share pictures you have permission to use.

</details>

## Reporting a problem

Include the plugin version, the steps you took, the expected result and what each person saw. For performance issues, compare FPS from the same camera angle before, during and after stamping. Hide player names, skin previews and file paths. Never share your settings folder or connection key.

## Testing builds

[Checksums](SHA256SUMS)

- **Current 0.2.5.1** · [Plugin ZIP](SharpieStudio-0.2.5.1-dist.zip) · [Matching source](SharpieStudio-0.2.5.1-source.zip)
- **Previous 0.2.5.0** · [Plugin ZIP](SharpieStudio-0.2.5.0-dist.zip) · [Matching source](SharpieStudio-0.2.5.0-source.zip)
- **Earlier 0.2.4.5** · [Plugin ZIP](SharpieStudio-0.2.4.5-dist.zip) · [Matching source](SharpieStudio-0.2.4.5-source.zip)

Older releases remain in [Git history](https://github.com/mendeko/Sharpie-Test/tree/98095b68e0082f704d9b73b3b2fd70f14b1a4267/testing). Versions before 0.2.5.0 can share imports and skip INK2 saves. Back up your Designs folder before switching versions.

**Sharpie Studio © 2026 Mendeko** · [GNU AGPLv3](../LICENSE)
