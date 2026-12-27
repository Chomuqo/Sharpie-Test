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
- Save your drawing in **Library** before updating and keep your plugin data. Players on 0.2.1.1 must update to share with this version.

### Sharing & Privacy

Sharpie uses your character’s name and home world to create a matching code on your PC. This helps Sharpie recognize you and remember your permissions.

When you connect, Sharpie sends that code, a connection key, pairing and permission details, and stamp artwork over an encrypted connection. Sharpie processes skin textures and sampled skin tones on your PC. Pictures you import become part of the artwork when you stamp them.

Pending artwork expires after 15 minutes. Approved shared marks last up to two hours and clear sooner if the artist or wearer disconnects or their pairing ends. Removing a mark leaves any separately saved copies intact.

**Official 0.2.2.0** connects automatically when you log in. Turn off **Access → Automatic sync** to work offline. The artist and wearer see pending artwork. After approval, nearby players paired with both can see the mark. Your rules can approve requests automatically. Each character has 13 spots, including pending requests.

**[Testing 0.2.3.1](testing/README.md#privacy--data-handling)** starts offline for each new character. You choose who can paint you and who can see your marks. Turn on **Access → Privacy mode** to disconnect. Testing 0.2.3.0 and 0.2.3.1 share a separate service.

In both versions, closing the window leaves enabled sync running.

<details>
<summary>Technical details</summary>

- **Matching.** Sharpie uses SHA-256 to turn a character’s name and home world into a repeatable code. Someone who knows both can recognize the code and may be able to tell when you’re online. The service relies on player-reported characters and pairings. It cannot verify game account ownership.
- **Reconnecting.** Sharpie generates a random connection key for each character on your PC. Windows protects the saved key. The service keeps the matching code and a fingerprint of the key so it can recognize returning players. Changing PCs or resetting plugin data can interrupt access.
- **Artwork.** Sharpie uses an encrypted WebSocket to send cropped stamp artwork, placement and texture dimensions, approval decisions and permission to keep a mark. The service processes that data to deliver stamps. For 24 hours after placement, it keeps the stamp code and the artist’s matching code to prevent duplicate submissions.
- **Nearby pairs.** Official sends matching codes for nearby players paired through PlayerSync or Lightless. Testing compares temporary codes locally and sends matches with their permissions for that session. See the [testing privacy guide](testing/README.md#privacy--data-handling) for the approval and visibility settings.
- **Local processing.** Sharpie reads local skin textures to display stamps. The skin tone sample helps you preview colors on the drawing board. Skin texture pixels, the sample and file paths stay out of the stamp. Sharpie’s PMP exporter lets you keep another artist’s work on your own eligible skin with their permission.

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
