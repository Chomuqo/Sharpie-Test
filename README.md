<img src="studio-icon.png" align="right" width="76" alt="Sharpie Studio quill">

# Sharpie Studio

Draw a stamp in FFXIV, place it on your character or share it with a friend. Imported images stay on your character. You can draw offline.

**By Mendeko** · Dalamud API 15 · [Studio guide](release/README.md) · [Sharing & privacy](#sharing--privacy) · [Report a problem](https://github.com/mendeko/Sharpie-Test/issues/new)

| Channel | Version | Highlights |
| --- | --- | --- |
| **Official** | [0.2.8.0](release/README.md) | Face painting and sync, one-sided face and body conversions, and stamps that keep their timers during travel |
| **Testing** | [0.2.7.14](testing/README.md) | Included in Official. The separate feed stays available for testers. |

## Install in Dalamud

1. Open `/xlsettings` → **Experimental → Custom Plugin Repositories**. Add the address below once and save.

   ```text
   https://raw.githubusercontent.com/mendeko/Sharpie-Test/main/pluginmaster.json
   ```

2. Save any drawing before updating. Open `/xlplugins` and install **Sharpie Studio** by **Mendeko**. Keep only one copy enabled. Leave **Receive plugin testing versions** off for Official.
3. In game, type `/sharpie`. Choose **Stay offline** to draw right away or review privacy and click **Enable sync**. Choose your character, draw, then click **Stamp**. Press **Esc** to finish placing it.

**Updating from Official 0.2.7.0 or Testing 0.2.7.14?** Your privacy choice carries over on the same character and PC. Reloading Sharpie ends your session and clears temporary marks.

## What’s new in 0.2.8.0

- **[Face painting and sync](release/README.md#stamping-and-sharing).** Aim at a face or body. Sharpie picks the surface automatically. Face Sync starts on and follows your existing permissions. Turn it off in **Access** to keep new stamps that touch your face local. A saved choice from Testing carries over.
- **[One-sided stamps](release/README.md#when-stamps-show-on-both-sides).** Seeing the same mark on both cheeks or limbs? Use **Convert & Export → Converter** to make a private Penumbra mod for a supported face or body, including more custom sculpts.
- **[Changing areas](release/README.md#taking-stamps-into-a-venue).** Approved marks keep their original expiry when you travel during a session.
- **[Diagnostics](release/README.md#diagnostics).** Check which face material Sharpie found, why a scan stopped or where a stamp landed.

## In the studio

| Tab | What you can do |
| --- | --- |
| **Draw** | Aim, rotate and resize a stamp on visible skin. |
| **Import** | Add a private image to a drawing for your own character. |
| **Library** | Save your designs or add **RAWR! Hands Off My Man!** from **Official stamps**. |
| **Marks** | Remove a stamp on you or withdraw your stamps on others. |
| **Access** | Set painting permissions, choose viewers or go offline with **Privacy Mode**. |
| **Convert & Export** | Convert a face or body, save your own marks as transparent artwork or make a personal skin copy. |

## Sharing & Privacy

**You choose who paints and who sees it.** New characters start with **Ask first** for painting and **All eligible pairs** for visibility. Choose **Private** to limit a shared stamp to wearer and artist. Viewers normally need a link to both. Existing viewers can stay while linked to the wearer and allowed by their settings. Artists can allow new viewers after leaving by enabling **New viewers while I’m away** before placing the stamp.

**Approved stamps last up to two hours.** The wearer’s PC keeps the approved artwork in memory and can resend it through the service to eligible viewers. Ending the wearer’s sync session clears received stamps. Leaving as the artist can leave your work visible. Use **Marks** to withdraw it. Saved copies remain.

**Closing Studio leaves sync running.** Privacy Mode stops sync and official stamp downloads. Online artwork is unscreened and may be explicit or offensive. Use **Access** to hide artwork or block players.

<details>
<summary>What leaves my PC?</summary>

Sharpie includes a short layout code with shared face stamps so viewers can check compatibility. **Face Sync** starts on and remembers your choice per character in **Access**. Your audience and painting permissions still apply. [How Face Sync works](release/README.md#who-can-see-a-face-stamp)

Sync sends a character matching code, a connection key, pairing codes, permissions and shared artwork over an encrypted connection. Temporary codes can include nearby PlayerSync or Lightless pairs who do not use Sharpie. Skin textures, sampled tones and imported images stay local to Sharpie.

The service forwards artwork without saving the stamp image in its database. It tracks permissions, viewers, artwork fingerprints and expiry. It keeps artist and stamp codes for 24 hours to prevent repeats. Your character code and device key fingerprint have no scheduled expiry.

Cloudflare sees your public IP during sync and official stamp downloads. The download request omits your character code and key. Check your other plugins before enabling an exported skin mod.

[Full privacy details and time limits](release/README.md#privacy--data-handling) · [Viewer settings](release/README.md#who-can-see-stamps-on-me)

</details>

## Official releases

**0.2.8.0** · [Plugin ZIP](release/SharpieStudio-0.2.8.0-dist.zip) · [Matching source](release/SharpieStudio-0.2.8.0-source.zip) · [Checksums](release/SHA256SUMS) · [Build instructions](release/README.md#build-and-verify)

### Help improve Sharpie

[Report a problem or suggest an improvement](https://github.com/mendeko/Sharpie-Test/issues/new). Include your version, steps and what each person saw. Remove player names and private artwork. Never post your settings folder or connection key.

Independent builds and forks are welcome and remain unofficial. A change becomes official when Mendeko approves it and publishes it through the Sharpie Studio feed.

---

**Sharpie Studio © 2026 Mendeko** · [GNU AGPLv3](LICENSE) · [Release notice](NOTICE.md)
