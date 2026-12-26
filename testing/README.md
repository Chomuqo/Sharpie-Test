# Sharpie Studio · Testing 0.2.2.2

Draw or import a design and stamp it on yourself or a friend. Open with `/sharpie`.

## Update through Dalamud

1. In `/xlplugins`, use **Sharpie Studio** by Mendeko. If the separate **Sharpie Studio Testing** plugin is installed, disable it first. Only one plugin can use `/sharpie`.
2. Enable plugin testing in Dalamud. Right-click **Sharpie Studio** and check **Receive plugin testing versions**. Close and reopen `/xlplugins` if it was already checked.
3. Apply the update to **0.2.2.2**. Open `/sharpie` to see the testing version in the window title. The normal repository URL stays the same.

This build uses your Studio access rules, designs and live sync. New shortcuts are saved separately, leaving the original placement file intact. The standalone testing plugin has its own settings. Unchecking testing stops future test updates. It does not immediately downgrade the installed version. To return to the stable channel without reinstalling, wait for a newer official version. Avoid resetting plugin data.

If you need the [regular repository URL](../README.md#install-in-dalamud), use the same one as the official build.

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

[Testing ZIP](SharpieStudio-0.2.2.2-dist.zip) · [Matching source and build instructions](SharpieStudio-0.2.2.2-source.zip) · [Checksums](SHA256SUMS)

### Standalone testing 0.2.2.1

The [separate feed](pluginmaster.json) still works for existing installations of **Sharpie Studio Testing**. It has its own settings and uses live sync. The checkbox on **Sharpie Studio** uses the regular repository above. Keep only one plugin enabled.

[Standalone ZIP](SharpieStudioTesting-0.2.2.1-dist.zip) · [Standalone source](SharpieStudioTesting-0.2.2.1-source.zip) · [Previous builds](https://github.com/mendeko/Sharpie-Test/tree/f2c776a83d6c3f5b2991b0ad3db5c64d35b82e74/testing)

**Sharpie Studio © 2026 Mendeko** · [GNU AGPLv3](../LICENSE)
