# Sharpie Studio · Testing 0.2.3.1

Open `/sharpie` in game. Choose **Stay offline** to draw and stamp yourself, or **Enable test sync** to share with friends. Each character starts offline. Change your choice under **Access → Privacy mode**. Closing Studio leaves enabled sync running.

## Get the update

Save your current design in **Library**. Use the [usual repository](../README.md#install-in-dalamud). Enable plugin testing in Dalamud. Right-click **Sharpie Studio** in `/xlplugins`, check **Receive plugin testing versions**, reopen the installer and update to **0.2.3.1**. Keep other copies disabled.

This update clarifies the welcome screen and **Access → How sharing works**. Your settings and permissions stay the same. Players on testing **0.2.3.0** and **0.2.3.1** can share with each other when both enable test sync. Official uses a separate service.

## Try it with a friend

1. Pair through PlayerSync or Lightless and choose a nearby linked tester. A mint dot means you’re connected.
2. With **Ask first**, click **Ask to paint**. This sends a request without any art. The other player can decline, allow one placement or choose a longer permission.
3. Paint access includes aiming and local skin tone sampling. One placement expires within two minutes. After placement the wearer reviews the stamp. Session and permanent approvals also accept new artwork automatically.
4. Under **Access**, choose who else can see marks on your body. By default, only you and each mark’s artist see it. Self stamps stay local in this mode. Additional viewers must be linked to both people. **Selected players** lets you choose individual viewers. Seeing someone’s marks never grants permission to paint them.
5. Try **Revoke access**, **Block**, removing an accepted mark, and switching to **Privacy mode**. Check both screens. Close Studio before changing zones and verify no old approval follows you to a new player.

## Privacy & data handling

Sharpie uses your character’s name and home world to create a matching code on your PC. This helps Sharpie recognize you and remember your permissions.

When you connect, Sharpie sends that code, a connection key, pairing and permission details, and stamp artwork over an encrypted connection. Sharpie processes skin textures and sampled skin tones on your PC. Pictures you import become part of the artwork when you stamp them.

Pending artwork expires after 15 minutes. Approved shared marks last up to two hours and clear sooner if the artist or wearer disconnects or their pairing ends. Removing a mark leaves any separately saved copies intact.

You control who can paint you and who can see your marks. By default, only you and the artist see each mark. Use **Access → Privacy mode** anytime to disconnect and keep drawing offline. Closing Studio leaves enabled sync running.

<details>
<summary>Technical details</summary>

- **Matching.** Sharpie uses SHA-256 to turn a character’s name and home world into a repeatable code. Someone who knows both can recognize the code and may be able to tell when you’re online. The service relies on player-reported characters and pairings. It cannot verify game account ownership.
- **Reconnecting.** Sharpie generates a random connection key for each character on your PC. Windows protects the saved key. The service keeps the matching code and a fingerprint of the key so it can recognize returning players. Changing PCs or resetting plugin data can interrupt access.
- **Artwork.** Sharpie uses an encrypted WebSocket to send cropped stamp artwork, placement and texture dimensions, approval decisions and permission to keep a mark. The service processes that data to deliver stamps. For 24 hours after placement, it keeps the stamp code and the artist’s matching code to prevent duplicate submissions.
- **Nearby pairs.** Your client compares temporary matching codes from the test service with nearby PlayerSync or Lightless pairs on your PC. It sends back matches and their permissions for that session. Both players’ plugins must confirm the pairing. Linked players can receive each other’s matching codes.
- **Paint access.** An initial request under **Ask first** contains no artwork. The request and any one-time grant each expire within two minutes. One placement uses up the grant. The wearer then reviews the artwork. Session and permanent approvals allow aiming, local skin tone sampling and automatic acceptance.
- **Local rendering.** Sharpie reads locally available skin textures to display permitted marks. The **Skin tone** paper option samples a permitted target’s color for the drawing background. Skin texture pixels, the paper sample and local file paths stay out of the stamp. Other plugins handle their own data.
- **Saved copies.** Sharpie’s PMP exporter works on your own eligible skin. Keeping another artist’s stamp requires their permission. Only share pictures you have permission to use.

</details>

## Reporting a problem

Include the plugin version, the steps you took, the expected result and what each person saw. For performance issues, compare FPS from the same camera angle before, during and after stamping. Hide player names, skin previews and file paths. Never share your settings folder or connection key.

[Testing ZIP](SharpieStudio-0.2.3.1-dist.zip) · [Client source and build instructions](SharpieStudio-0.2.3.1-source.zip) · [Checksums](SHA256SUMS)

[Previous test 0.2.3.0](SharpieStudio-0.2.3.0-dist.zip) · [Previous source](SharpieStudio-0.2.3.0-source.zip)

[Previous test 0.2.2.15](SharpieStudio-0.2.2.15-dist.zip) · [Previous source](SharpieStudio-0.2.2.15-source.zip)

[Previous test 0.2.2.14](SharpieStudio-0.2.2.14-dist.zip) · [Previous source](SharpieStudio-0.2.2.14-source.zip)

[Earlier test 0.2.2.12](SharpieStudio-0.2.2.12-dist.zip) · [Previous source](SharpieStudio-0.2.2.12-source.zip)

[Earlier test 0.2.2.11](SharpieStudio-0.2.2.11-dist.zip) · [Earlier source](SharpieStudio-0.2.2.11-source.zip)

[Earlier test 0.2.2.10](SharpieStudio-0.2.2.10-dist.zip) · [Earlier source](SharpieStudio-0.2.2.10-source.zip)

[Earlier test 0.2.2.7](SharpieStudio-0.2.2.7-dist.zip) · [Earlier source](SharpieStudio-0.2.2.7-source.zip)

[Earlier test 0.2.2.6](SharpieStudio-0.2.2.6-dist.zip) · [Earlier source](SharpieStudio-0.2.2.6-source.zip)

[Earlier test 0.2.2.3](SharpieStudio-0.2.2.3-dist.zip) · [Earlier source](SharpieStudio-0.2.2.3-source.zip)

**Sharpie Studio © 2026 Mendeko** · [GNU AGPLv3](../LICENSE)
