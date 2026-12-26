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

### Sharing & Privacy

Sharpie automatically shares your stamps with nearby Sharpie users paired through Lightless or PlayerSync.

- Your skin files, file paths and saved designs stay on your PC.
- Manage who can stamp you through the **Access** tab. These settings control what you see locally.
- Syncing continues while logged in, even when the window is closed. Disable Sharpie to stop syncing.

<details>
<summary>What information is shared?</summary>

The sync service receives a plugin token, character and pair IDs, update versions, stamp artwork and placement information. Other players may see stamps before you approve them.

</details>

### Help improve Sharpie

Want to add something to Sharpie Studio? [Suggest an improvement](https://github.com/mendeko/Sharpie-Test/issues/new?title=Idea+for+Sharpie+Studio+%E2%80%94+&body=%23%23%23+What+would+you+like+to+add+or+improve%3F%0A%0A%0A%23%23%23+How+would+this+help+someone+using+Sharpie%3F%0A%0A%0A%23%23%23+Would+you+like+to+work+on+it+yourself%3F+%28optional%29%0A%0A) before you start a new feature so we can talk it through together.

Found a bug? [Report it here](https://github.com/mendeko/Sharpie-Test/issues/new). If you already have a fix, send a pull request or link to your code in the issue. A quick note about what you changed and how you tested it helps me review it.

### Official releases

Independent builds and forks are welcome and remain unofficial. A change becomes official when Mendeko reviews it, accepts it and publishes it through the [Sharpie Studio feed](https://raw.githubusercontent.com/mendeko/Sharpie-Test/main/pluginmaster.json).

**Studio 0.2.1.1**

[Plugin ZIP](https://raw.githubusercontent.com/mendeko/Sharpie-Test/main/SharpieStudio-0.2.1.1-dist.zip) · [Matching source and build instructions](https://raw.githubusercontent.com/mendeko/Sharpie-Test/main/SharpieStudio-0.2.1.1-source.zip) · [SHA-256 checksums](SHA256SUMS)

---

**Sharpie Studio © 2026 Mendeko** · [GNU AGPLv3](LICENSE)
