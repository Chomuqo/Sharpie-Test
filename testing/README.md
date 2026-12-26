# Sharpie Studio Testing 0.2.2.1

Draw or import a design and stamp it on yourself or a friend. Open with `/sharpie`. The [official release](../README.md) stays separate.

## Switch to Testing

1. Open `/xlplugins` and disable **Sharpie Studio** and any older Sharpie versions before installing Testing. You can keep Studio installed. Only one version can use `/sharpie` at a time.
2. Open `/xlsettings` → **Experimental** → **Custom Plugin Repositories**. Add the following URL, click **+**, make sure the entry is enabled and choose **Save and Close**.

   ```text
   https://raw.githubusercontent.com/mendeko/Sharpie-Test/main/testing/pluginmaster.json
   ```

3. In `/xlplugins`, install **Sharpie Studio Testing** by **Mendeko**. Open `/sharpie` and review **Access**. Testing starts with its own permissions, shortcuts, favorites and design library.

**Testing uses the live Sharpie service.** Nearby pairs can see your stamps. To switch back, disable **Sharpie Studio Testing** before re-enabling **Sharpie Studio**.

If the quill still shows as a question mark after updating, fully exit FFXIV and reopen it to refresh Dalamud’s icon cache.

## Placement controls

In **Draw → Controls**, click the binding beside an action. Press a key, click the middle or a side mouse button, or scroll the wheel. You can hold Alt, Ctrl or Shift while doing this. Press **Esc** to cancel or right-click a binding to clear it.

| Action | Default |
| --- | --- |
| Shrink or enlarge | `[` or `]` |
| Rotate | `,` or `.` |
| Resize with the wheel | Alt + wheel |
| Rotate with the wheel | Ctrl + wheel |
| Rotate by 1° | Ctrl + Shift + wheel |
| Inspect the mesh | Hold Shift |

Shortcuts adjust your stamp only during placement with the cursor in the game world. FFXIV or another plugin may also respond, so choose bindings that are free in your setup.

To try the controls, draw a mark, click **Stamp** and move your cursor out of the window. Watch the size and angle near your cursor. You can adjust them before clicking a character. Press **Esc** to finish without placing a stamp.

[Plugin ZIP](SharpieStudioTesting-0.2.2.1-dist.zip) · [Matching source and build instructions](SharpieStudioTesting-0.2.2.1-source.zip) · [Checksums](SHA256SUMS)

[Previous testing build and source](https://github.com/mendeko/Sharpie-Test/tree/519bb53c77fe72a5985fae47547672853e7ca64d/testing)

**Sharpie Studio © 2026 Mendeko** · [GNU AGPLv3](../LICENSE)
