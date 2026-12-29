<p align="center">
  <img src="studio-icon.png" width="64" height="64" alt="Sharpie Studio quill">
</p>
<h1 align="center">Sharpie Studio</h1>
<p align="center"><strong>Draw on your character in FFXIV, or paint with friends who give permission.</strong></p>
<p align="center">
  <a href="#install-in-dalamud">Install</a> ·
  <a href="release/README.md">Studio guide</a> ·
  <a href="#sharing--privacy">Privacy</a> ·
  <a href="testing/README.md">Testing</a> ·
  <a href="#official-releases">Downloads</a>
</p>

| Channel | Build | Which one should I use? |
| --- | --- | --- |
| **Official** | [0.2.8.0](release/README.md) | Current Sharpie release for Dalamud API 15. Includes face painting, one-sided layouts and travel fixes. |
| **Testing** | [0.2.7.14](testing/README.md) | Previous preview. Its features are in Official. The separate feed remains available for testers. |

> [!IMPORTANT]
> Sharpie is a third-party plugin distributed through a custom repository. “Official” means the project’s release channel. [Dalamud’s main repository review](https://dalamud.dev/plugin-publishing/approval-process/) does not cover custom feeds. [Square Enix prohibits unauthorized mods](https://support.na.square-enix.com/rule.php?id=5382&la=1&tag=users_en). Using them can lead to account suspension or a permanent ban. Drawing offline in Sharpie still uses a game plugin.

## Install in Dalamud

1. Open `/xlsettings` → **Experimental → Custom Plugin Repositories**. Add the address below once, then save.

   ```text
   https://raw.githubusercontent.com/mendeko/Sharpie-Test/main/pluginmaster.json
   ```

2. **Save your drawing before updating.** In `/xlplugins`, install or update **Sharpie Studio** by **Mendeko**. Leave **Receive plugin testing versions** off for Official. Keep only one copy enabled.
3. Open `/sharpie`. On first use, choose **Stay offline** or review the privacy notice before enabling sync. In **Draw**, select yourself, draw a shape and choose **Stamp**. Press **Esc** to stop placing it.

Upgrading from Official 0.2.7.0 or Testing 0.2.7.14 preserves your privacy choice on the same character and PC. Reloading the plugin ends the current session and clears temporary marks.

## What’s new in 0.2.8.0

| If you want to… | Start here |
| --- | --- |
| Paint a cheek, an arm or both | [Draw](release/README.md#stamping-and-sharing) checks the surface under the cursor automatically. |
| Keep a stamp on just one side | Aim at your own character. If the mark appears twice, try [Convert & Export → Converter](release/README.md#when-stamps-show-on-both-sides). |
| Take an approved mark into a venue | [Changing areas](release/README.md#taking-stamps-into-a-venue) keeps the original timer running while the wearer stays connected. |
| Find out why a sculpt won’t take ink | Open [Diagnostics](release/README.md#diagnostics) after a scan or stamp. Check the latest result and any warning. |

**Using the converter?** Keep the original mods enabled. Save the new package, import it into your personal Penumbra collection at a higher priority, enable it and redraw. Check for **Sharpie layout** in Diagnostics. Each face or body conversion is a private copy. Only copy resources you have permission to use. Other sync plugins may share installed files.

## In the studio

**Draw** places stamps. **Import** adds images for your own character. **Library** saves designs and favorites. **Marks** removes stamps or withdraws work you placed on others. **Access** controls permissions. **Convert & Export** makes layouts, transparent artwork or eligible skin copies.

## Sharing & Privacy

- **Start offline if you prefer.** Closing the studio window leaves sync running. Use **Access → Privacy Mode** to disconnect and stop new official stamp downloads.
- **Choose who paints and who sees it.** New characters start with **Ask first** for painting and **All eligible pairs** for visibility. **Private** limits a shared mark to the wearer and artist. Your own self-stamps stay local with that audience.
- **Face Sync is on by default.** Both players need compatible versions and Face Sync enabled to paint a friend’s face. A saved choice carries over. Turn it off to keep new stamps touching your own face local. Use **Marks** to remove earlier stamps.
- **Approved stamps last up to two hours.** The wearer can resend them to eligible viewers. New viewers while the artist is away require the artist’s permission. Ending the wearer’s sync session clears received stamps. Saved copies remain.
- **Online artwork is unscreened** and may be explicit or offensive. Use **Access** to hide artwork or block players. Imported images and drawings containing them stay local in Sharpie.

<details>
<summary><strong>What leaves my PC when I connect?</strong></summary>

Sharpie sends a character matching code, a connection key, temporary pairing codes, permissions and shared artwork over an encrypted connection. Pairing can include codes for nearby PlayerSync or Lightless pairs who do not use Sharpie. Shared face marks include a layout code so viewers can check compatibility. Skin textures, models, sampled tones and conversion files stay on your PC in Sharpie.

The service forwards artwork without saving stamp images in its database. It tracks permissions, viewers, artwork fingerprints and expiry. Artist and stamp codes stay for 24 hours to prevent repeats. Character codes and device key fingerprints have no scheduled expiry.

Cloudflare sees the public IP address during sync and official stamp downloads. The artwork download request omits your character code and connection key.

[Full privacy details and time limits](release/README.md#privacy--data-handling) · [Viewer settings](release/README.md#who-can-see-stamps-on-me) · [Face layout checks](release/README.md#who-can-see-a-face-stamp)

</details>

## Official releases

**0.2.8.0** · [Plugin ZIP](release/SharpieStudio-0.2.8.0-dist.zip) · [Matching source](release/SharpieStudio-0.2.8.0-source.zip) · [Checksums](release/SHA256SUMS) · [Build instructions](release/README.md#build-and-verify)

## Report a problem

[Open an issue](https://github.com/mendeko/Sharpie-Test/issues/new). Include the version, what you tried, what you expected and what happened. For sync issues, mention what each person saw. Review any Diagnostics excerpt before posting. Leave out names, local paths, artwork, mod files, full logs, settings and connection keys.

Independent builds and forks are welcome and remain unofficial. A change becomes official when Mendeko approves it and publishes it through the Sharpie Studio feed.

---

**Sharpie Studio © 2026 Mendeko** · Dalamud API 15 · [GNU AGPLv3](LICENSE) · [Release notice](NOTICE.md)
