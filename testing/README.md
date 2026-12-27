# Sharpie Studio · Testing 0.2.2.7

Draw or import a design and stamp it on yourself or a friend. Open with `/sharpie`.

## Get the update

Use the [usual repository](../README.md#install-in-dalamud). In Dalamud, enable plugin testing, then right-click **Sharpie Studio** in `/xlplugins` and check **Receive plugin testing versions**. Reopen the installer and update to **0.2.2.7**. Keep other copies of Sharpie disabled.

Sync starts automatically. Testing versions 0.2.2.6 and 0.2.2.7 use the same server. The official build and earlier tests use separate services.

## Frame rate test

This build checks nearby characters together and skips repeated skin lookups while stamps stay in place.

Compare FPS from the same camera angle before stamping, with a stamp visible, and after removing it. End placement with **Esc** and close Studio before each reading. If the slowdown persists, include the number of marked characters and whether changing gear affected it.

## Who sees my stamps?

With **Ask first**, only the artist and recipient see a pending request. The artist gets a reply when you decide.

- **Accept** shares the stamp with nearby testers paired with both players through PlayerSync or Lightless.
- **Decline** removes it. Use **Marks** to remove an accepted stamp later.
- **Access** lets you set a default, edit individual rules and turn off automatic sync. Blocks carry over. Review past approvals before allowing someone again.

The 13 slots include pending stamps. Pending requests expire after 15 minutes. Shared stamps last up to two hours and clear sooner if the artist or recipient disconnects or loses pairing. Saving a separate copy requires permission. Start low when trying the eight louder alerts.

## Testing notes

Test with trusted friends. The first installation to connect claims the character for this test. Keep your settings on the original PC. Resetting plugin data or switching PCs can interrupt access. This test cannot verify ownership of a game account.

Studio sends a connection key, character and nearby pair IDs, cropped art, placement and approval details while enabled. Closing the window leaves sync running. Skin files, paths and the design library stay on your PC.

[Testing ZIP](SharpieStudio-0.2.2.7-dist.zip) · [Source and build instructions](SharpieStudio-0.2.2.7-source.zip) · [Checksums](SHA256SUMS)

[Previous test 0.2.2.6](SharpieStudio-0.2.2.6-dist.zip) · [Previous source](SharpieStudio-0.2.2.6-source.zip)

[Earlier test 0.2.2.3](SharpieStudio-0.2.2.3-dist.zip) · [Earlier source](SharpieStudio-0.2.2.3-source.zip)

**Sharpie Studio © 2026 Mendeko** · [GNU AGPLv3](../LICENSE)
