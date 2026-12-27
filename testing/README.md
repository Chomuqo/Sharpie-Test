# Sharpie Studio · Testing 0.2.3.0

Open `/sharpie` in game. Choose **Stay offline** to draw and stamp yourself, or **Enable test sync** to share with friends. Each character starts offline. Change your choice under **Access → Privacy mode**. Closing Studio leaves enabled sync running.

## Get the update

Save your current design in **Library**. Use the [usual repository](../README.md#install-in-dalamud). Enable plugin testing in Dalamud. Right-click **Sharpie Studio** in `/xlplugins`, check **Receive plugin testing versions**, reopen the installer and update. Keep other copies disabled.

**Both players need 0.2.3.0 and test sync enabled.** Testing now has a separate service. Official and older versions cannot join this test. Earlier approvals need review. Existing blocks carry over.

## Try it with a friend

1. Pair through PlayerSync or Lightless and choose a nearby linked tester. A mint dot means you’re connected.
2. With **Ask first**, click **Ask to paint**. This sends a request without any art. The other player can decline, allow one placement or choose a longer permission.
3. Paint access includes aiming and local skin tone sampling. One placement expires within two minutes. After placement the wearer reviews the stamp. Session and permanent approvals also accept new artwork automatically.
4. Under **Access**, choose who else can see marks on your body. By default, only you and each mark’s artist see it. Self stamps stay local in this mode. Additional viewers must be linked to both people. **Selected players** lets you choose individual viewers. Seeing someone’s marks never grants permission to paint them.
5. Try **Revoke access**, **Block**, removing an accepted mark, and switching to **Privacy mode**. Check both screens. Close Studio before changing zones and verify no old approval follows you to a new player.

## What is shared

Sharpie reads local textures to render authorized marks. The Skin tone paper option samples a permitted target locally. The stamp contains the placed artwork and layout. Sharpie excludes underlying texture pixels, the sampled paper color and local file paths. Imported pictures become artwork if you stamp them. Only share pictures you have permission to use.

Sync sends an installation key, character ID derived from name and home world, matched pair permissions, decisions and artwork. Other connected testers with a known character name and world may recognize online presence. This service cannot verify game account ownership. Use trusted pairs. Your first connection links a character to a key on your PC. Keep your settings safe.

Each body holds up to 13 marks. Pending artwork expires after 15 minutes. Accepted shared stamps expire after two hours or sooner when a participant disconnects or loses pairing. Removing a stamp cannot erase separately saved copies. The built-in PMP exporter works only on your own eligible skin and requires permission to keep another artist’s stamp. Other plugins have their own data practices.

## Reporting a problem

Include the plugin version, the steps you took, the expected result and what each person saw. For performance issues, compare FPS from the same camera angle before, during and after stamping. Hide player names, skin previews and file paths. Never share your settings folder or device key.

[Testing ZIP](SharpieStudio-0.2.3.0-dist.zip) · [Client source and build instructions](SharpieStudio-0.2.3.0-source.zip) · [Checksums](SHA256SUMS)

[Previous test 0.2.2.15](SharpieStudio-0.2.2.15-dist.zip) · [Previous source](SharpieStudio-0.2.2.15-source.zip)

[Previous test 0.2.2.14](SharpieStudio-0.2.2.14-dist.zip) · [Previous source](SharpieStudio-0.2.2.14-source.zip)

[Earlier test 0.2.2.12](SharpieStudio-0.2.2.12-dist.zip) · [Previous source](SharpieStudio-0.2.2.12-source.zip)

[Earlier test 0.2.2.11](SharpieStudio-0.2.2.11-dist.zip) · [Earlier source](SharpieStudio-0.2.2.11-source.zip)

[Earlier test 0.2.2.10](SharpieStudio-0.2.2.10-dist.zip) · [Earlier source](SharpieStudio-0.2.2.10-source.zip)

[Earlier test 0.2.2.7](SharpieStudio-0.2.2.7-dist.zip) · [Earlier source](SharpieStudio-0.2.2.7-source.zip)

[Earlier test 0.2.2.6](SharpieStudio-0.2.2.6-dist.zip) · [Earlier source](SharpieStudio-0.2.2.6-source.zip)

[Earlier test 0.2.2.3](SharpieStudio-0.2.2.3-dist.zip) · [Earlier source](SharpieStudio-0.2.2.3-source.zip)

**Sharpie Studio © 2026 Mendeko** · [GNU AGPLv3](../LICENSE)
