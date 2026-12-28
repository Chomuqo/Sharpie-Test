# Sharpie Studio · Testing archive

[Install the official release](../README.md#install-in-dalamud) · [Studio guide](../release/README.md) · [Verify a download](SHA256SUMS)

The main feed serves **0.2.6.0**. These three builds are kept for rollback. Each download has its matching source.

| Testing version | Sync compatibility | Files |
| --- | --- | --- |
| **0.2.5.4** | Works with 0.2.6.0 and restores stamps after a redraw. | [Plugin](SharpieStudio-0.2.5.4-dist.zip) · [Source](SharpieStudio-0.2.5.4-source.zip) |
| **0.2.5.3** | Works with 0.2.6.0. Stamps can disappear after a redraw. | [Plugin](SharpieStudio-0.2.5.3-dist.zip) · [Source](SharpieStudio-0.2.5.3-source.zip) |
| **0.2.5.2** | Offline drawing only. The previous sync protocol has retired. | [Plugin](SharpieStudio-0.2.5.2-dist.zip) · [Source](SharpieStudio-0.2.5.2-source.zip) |

## Before rolling back

Save your drawing and back up your configuration and Designs folder. Changing versions ends your current session and clears temporary marks. Run only one copy of Sharpie Studio at a time. Switching privacy revisions can prompt you to review sharing again.

The [separate testing feed](pluginmaster.json) points to 0.2.5.4. Dalamud may keep a higher version already installed. Adding the testing feed does not guarantee a downgrade. Use the normal repository for official updates.

[Report an issue](https://github.com/mendeko/Sharpie-Test/issues/new) with the version, steps and what each person saw. Leave out names, private art and settings files.

**Sharpie Studio © 2026 Mendeko** · [GNU AGPLv3](../LICENSE)
