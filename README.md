<img src="studio-icon.png" width="64" align="right" alt="">

# Sharpie Studio

**Official release 0.2.6.0** · Dalamud API 15 · by Mendeko

Draw a stamp, place it on yourself or a friend, and choose who can see it. Use **Library → Official stamps** for ready-made artwork. Images you import stay on your own character.

[Studio guide](release/README.md) · [Sharing & privacy](#sharing--privacy) · [Report a problem](https://github.com/mendeko/Sharpie-Test/issues/new) · [Testing 0.2.6.4](testing/README.md)

## Install in Dalamud

1. Open `/xlsettings` → **Experimental → Custom Plugin Repositories**. Add this address and save. If you already have it, skip to step 2.

   ```text
   https://raw.githubusercontent.com/mendeko/Sharpie-Test/main/pluginmaster.json
   ```

2. Save your drawing in **Library** before updating. Open `/xlplugins` and install or update **Sharpie Studio** by **Mendeko**. Keep only one copy enabled.
3. Type `/sharpie`. Choose **Enable sync** to share with friends or **Stay offline** to draw on your own. Once you’ve picked a painting target, click **Stamp**. Press **Esc** to finish.

**Coming from 0.2.4.0?** Update your group together. The previous release uses a different sync service. Open `/sharpie` to review privacy once per character. If you used testing 0.2.5.3 or 0.2.5.4, your choice carries over. To stay on official releases, turn off **Receive plugin testing versions**.

**Testing 0.2.6.4** targets skin turning black after stamping on female Hrothgar with Rue+ or Bibo+. It also improves Skin Copy preview and export. [Join testing and check the update](testing/README.md) using the same repository.

## What’s new

| In Studio | What you can do |
| --- | --- |
| **Library** | Add **RAWR! Hands Off My Man!** to a drawing or favorite it for later. |
| **Marks** | Keep approved stamps for up to two hours while connected, even if the artist leaves. Artists can see and remove their work when they return. |
| **Access** | Manage painting requests and viewers separately. Turn on **Privacy Mode** to disconnect. |
| **Export** | Save eligible self-stamps as transparent artwork or make a personal skin copy. |

When a character redraws, Sharpie restores the stamp on the newly loaded skin. You don’t need to add another stamp. The original timer keeps running.

### Sharing & Privacy

New characters start with **Ask first** for painting and **All eligible pairs** for visibility. Choose **Private** to limit a shared stamp to the wearer and artist. Viewers normally need links with both. Existing viewers can keep seeing a stamp while linked to the wearer. Artists can allow new viewers after leaving by enabling **Access → Sharing → New viewers while I’m away** before stamping. This starts off.

The wearer’s PC holds the approved artwork in memory and resends it when needed. The service forwards the artwork and stores verification records, including a fingerprint and the expiration time. It does not save the stamp image in its database. The wearer’s session ends on disconnect, logout, zone change or plugin reload, clearing received marks.

Sync sends matching codes, a connection key, pair and permission details and shared artwork over an encrypted connection. Cloudflare sees your public IP when you connect or download official stamps. Skin textures and sampled colors stay on your PC.

Closing Studio leaves sync running. **Privacy Mode** stops sync and official stamp downloads. Online artwork comes from other players and may be explicit or offensive. Use **Access** to hide artwork or block a player.

[Read the full privacy details and time limits](release/README.md#privacy--data-handling) · [Choose who can see your stamps](release/README.md#who-can-see-stamps-on-me)

## Official releases

**0.2.6.0** · [Plugin ZIP](release/SharpieStudio-0.2.6.0-dist.zip) · [Matching source](release/SharpieStudio-0.2.6.0-source.zip) · [Checksums](release/SHA256SUMS) · [Build instructions](release/README.md#build-and-verify)

### Help improve Sharpie

[Suggest an improvement](https://github.com/mendeko/Sharpie-Test/issues/new) before starting a new feature. For bug reports, include your version, steps to reproduce and what each person saw. Hide player names and private artwork. Never post your settings folder or connection key.

Independent builds and forks are welcome and remain unofficial. A change becomes official when Mendeko approves it and publishes it through the [Sharpie Studio feed](https://raw.githubusercontent.com/mendeko/Sharpie-Test/main/pluginmaster.json).

---

**Sharpie Studio © 2026 Mendeko** · [GNU AGPLv3](LICENSE) · [Release notice](NOTICE.md)
