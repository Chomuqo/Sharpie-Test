<img src="studio-icon.png" width="84" align="right" alt="">

# Sharpie Studio

Draw a design or import an image, then place it on your character or a nearby friend. Adjust the size and rotation as you aim. Open **Marks** to see what you’re wearing and **Access** to manage incoming stamps.

## Install in Dalamud

1. Open `/xlsettings` → **Experimental** → **Custom Plugin Repositories**. Add the URL below and save.

   ```text
   https://raw.githubusercontent.com/mendeko/Sharpie-Test/main/pluginmaster.json
   ```

2. In `/xlplugins`, disable any older **Sharpie** or **Sharpie Test** installation. Install or update **Sharpie Studio** by **Mendeko**.
3. Open `/sharpie`, choose **Painting target**, then draw and press **Stamp**. Click to place. Press **Esc** to finish.

### What changed in 0.2.2.0

- Preview your brush size and open **Advanced colors** from the right edge of the canvas.
- Choose an alert sound in **Access**, manage saved permissions and review requests. After upgrading from 0.2.1.1, check any rules you used to allow automatically. They may now ask you first.
- Use **Marks → Clear all** to remove marks on yourself. Locked marks stay unless you include them.
- **Official 0.2.2.0** and **testing 0.2.2.14** use the same body stamping tools and Cloudflare service. Players on 0.2.1.1 must update to share with this version. Save your drawing in **Library** before updating and keep your plugin data.

### Sharing & Privacy

Sharpie connects automatically when you log in. **Access → Automatic sync** lets you work locally. Closing the window leaves sync running.

- Requests stay between the artist and recipient until approved. Your rules can approve them automatically. After approval, other nearby Sharpie users paired with both people can see the mark. Each character has 13 spots, including pending requests.
- Your full skin files, paths and saved designs stay on your PC. Sharing sends a connection key, character and nearby pair IDs, cropped artwork, placement and approval details.
- Your first connection links the character to this installation. Sharpie relies on player-reported identities and pairings and cannot verify FFXIV account ownership. Use it with people you trust. Resetting plugin data or changing PCs can interrupt access.

<details>
<summary>How long are shared marks kept?</summary>

The service keeps a key fingerprint and character ID for reconnection. Pending requests expire after 15 minutes. Approved marks expire after two hours or sooner when the connection or pairing ends. A player may save a personal skin copy only if the artist allows it. Withdrawing a mark cannot erase a copy already saved.

</details>

### Help improve Sharpie

Want to add something to Sharpie Studio? [Suggest an improvement](https://github.com/mendeko/Sharpie-Test/issues/new?title=Idea+for+Sharpie+Studio+%E2%80%94+&body=%23%23%23+What+would+you+like+to+add+or+improve%3F%0A%0A%0A%23%23%23+How+would+this+help+someone+using+Sharpie%3F%0A%0A%0A%23%23%23+Would+you+like+to+work+on+it+yourself%3F+%28optional%29%0A%0A) before you start a new feature so we can talk it through together.

Found a bug? [Report it here](https://github.com/mendeko/Sharpie-Test/issues/new). If you already have a fix, send a pull request or link to your code in the issue. A quick note about what you changed and how you tested it helps me review it.

### Official releases

Independent builds and forks are welcome and remain unofficial. A change becomes official when Mendeko reviews it, accepts it and publishes it through the [Sharpie Studio feed](https://raw.githubusercontent.com/mendeko/Sharpie-Test/main/pluginmaster.json).

**Studio 0.2.2.0**

[Plugin ZIP](https://raw.githubusercontent.com/mendeko/Sharpie-Test/main/SharpieStudio-0.2.2.0-dist.zip) · [Matching source and build instructions](https://raw.githubusercontent.com/mendeko/Sharpie-Test/main/SharpieStudio-0.2.2.0-source.zip) · [SHA-256 checksums](SHA256SUMS)

**Previous official release · 0.2.1.1**

[Plugin ZIP](https://raw.githubusercontent.com/mendeko/Sharpie-Test/main/SharpieStudio-0.2.1.1-dist.zip) · [Matching source and build instructions](https://raw.githubusercontent.com/mendeko/Sharpie-Test/main/SharpieStudio-0.2.1.1-source.zip) · [SHA-256 checksums](SHA256SUMS)

---

**Sharpie Studio © 2026 Mendeko** · [GNU AGPLv3](LICENSE)
