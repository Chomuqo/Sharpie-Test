# Sharpie Studio · Testing 0.2.2.3

Draw or import a design and stamp it on yourself or a friend. Open with `/sharpie`.

## What to try in testing

- **Access** lets you edit a saved rule or reset it to your default, even when the player is offline. **Always block** prevents marks from appearing on your screen. **Use default** clears their rule. Older rules may show a short ID until you see the player again in Access.
- **Request alerts** are louder. Start at a low volume and try one of eight sounds, including Quill sweep, Ink bubbles and Star glint.
- **Shortcuts** in the header and **Draw → Controls** switch together. While aiming, Studio tries to keep placement shortcuts from triggering game actions. FFXIV or other plugins may still respond.
- **Marks** shows the selected body’s 13 shared slots. Turquoise drops are yours. Pink drops belong to other players.

## Update through Dalamud

1. In `/xlplugins`, use **Sharpie Studio** by Mendeko. If the separate **Sharpie Studio Testing** plugin is installed, disable it first. Only one plugin can use `/sharpie`.
2. Enable plugin testing in Dalamud. Right-click **Sharpie Studio** and check **Receive plugin testing versions**. Close and reopen `/xlplugins` if it was already checked.
3. Apply the update to **0.2.2.3**. Open `/sharpie` to see the testing version in the window title. The normal repository URL stays the same.

This build uses your Studio access rules, designs and live sync. New shortcuts are saved separately, leaving the original placement file intact. The standalone testing plugin has its own settings. Unchecking testing stops future test updates. It does not immediately downgrade the installed version. To return to the stable channel without reinstalling, wait for a newer official version. Avoid resetting plugin data.

Use the same [repository URL](../README.md#install-in-dalamud) as the official build.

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

The **Shortcuts** switch at the top and the smaller one in **Draw → Controls** share one saved setting. It starts on. Switch it off to use the size and rotation sliders while keeping your bindings. Left-click still stamps and right-click or Esc still finishes.

While you aim in the game world, Studio tries to reserve your placement clicks and exact shortcuts. Unassigned inputs, including ordinary scrolling with the default bindings, pass through. Text entry, UI interaction and focus loss pause the override. FFXIV and plugins that read inputs independently may still react. Studio leaves other plugins’ settings alone.

[Testing ZIP](SharpieStudio-0.2.2.3-dist.zip) · [Matching source and build instructions](SharpieStudio-0.2.2.3-source.zip) · [Checksums](SHA256SUMS)

Previous test 0.2.2.2 · [ZIP](SharpieStudio-0.2.2.2-dist.zip) · [Source](SharpieStudio-0.2.2.2-source.zip)

### Standalone testing 0.2.2.1

The [separate feed](pluginmaster.json) still works for existing installations of **Sharpie Studio Testing**. It has its own settings and uses live sync. The checkbox on **Sharpie Studio** uses the regular repository above. Keep only one plugin enabled.

[Standalone ZIP](SharpieStudioTesting-0.2.2.1-dist.zip) · [Standalone source](SharpieStudioTesting-0.2.2.1-source.zip) · [Previous builds](https://github.com/mendeko/Sharpie-Test/tree/f2c776a83d6c3f5b2991b0ad3db5c64d35b82e74/testing)

**Sharpie Studio © 2026 Mendeko** · [GNU AGPLv3](../LICENSE)
