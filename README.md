<p align="center">
  <img src="icon.png" width="96" height="96" alt="Tabbie icon">
</p>

# Tabbie

Tabbie makes grouped Dalamud windows behave like a single window. Collapse a group to its tab bar, switch tabs without reopening every window, or bring back a saved layout with one command.

For example, save Penumbra, Glamourer, and Customize+ as **Modding**. The next time you need them, type `/tabbie Modding` to open the windows and restore the group.

[GitHub project](https://github.com/AruteOwO/Tabbie) · [Report an issue](https://github.com/AruteOwO/Tabbie/issues)

## Installation

Tabbie is a third-party plugin for FINAL FANTASY XIV. This guide covers **v0.2.78**. If your installed version is older, some features may be unavailable.

1. Type `/xlsettings` in game and open **Experimental**.
2. Under **Custom Plugin Repositories**, paste the following URL.

   ```text
   https://raw.githubusercontent.com/AruteOwO/Tabbie/main/repo.json
   ```

3. Click **+** and save.
4. Open `/xlplugins`, search for **Tabbie**, and click **Install**.
5. Enable window docking in Dalamud settings if it’s off.

## Your first group

1. Open two Dalamud windows in the main game viewport.
2. Drag one window by its title bar onto the other and drop it on the center docking target.
3. Click the triangle to collapse the group. Click any tab to expand it with that window selected.
4. To save the group, open its **☰** menu, choose **Create group**, enter a name, and click **Create**.

Drag empty space on the tab bar to move the group. Double-click that space to collapse or expand it.

## Commands

| Command | Action |
| --- | --- |
| `/tabbie` | Open or close Tabbie settings and **Group presets**. |
| `/tabbie Modding` | Open the saved group named **Modding**. Replace Modding with your group name. |
| `/tabbie restore` | Expand open groups and clear Tabbie’s temporary pins, grouping locks, and click-through settings. Saved presets are kept. |

Names are case-insensitive and can contain spaces. For example, `/tabbie Raid Setup` opens **Raid Setup**. The name `restore` is reserved.

## Group presets

Open **Group presets** in `/tabbie` and click a saved name to load it. Tabbie skips windows that are already open and tries to open missing ones through their loaded plugins. If a window can’t open automatically, open it manually and try again.

**Moving a group saves its position automatically.** To save a different tab order, starting tab, size, or group settings, open **☰ → Update group**. Tabbie recognizes the same windows in any order. If the membership changes, review the suggested match before updating or choose **Create group** to save a separate layout.

| Action | What changes |
| --- | --- |
| **Edit** | Choose the starting tab, reorder or remove tabs, add an open window, or replace the stack with another open group. Click **Save** to keep the changes. |
| **Rename** | Change the saved name and the command used to open it. |
| **Delete** | Remove the preset. Open windows stay open. |

Groups opened from presets start locked. Manually created groups start unlocked.

## Group controls

Open **☰** on a grouped window to change how that group behaves.

| Control | What it does |
| --- | --- |
| **Pin Window** | Prevents moving and resizing the group. |
| **Make clickthrough** | Passes clicks through to the game. Click **☰** again to regain control. |
| **Lock grouping** | Hides individual tab close buttons and prevents tabs from being dragged out. Hold **Shift** before dragging to bypass the lock once. The group’s main **×** still closes the entire group. |
| **Opacity** | Adjusts the group’s opacity from 20% to 100%. |
| **Background Blur** | Adjusts blur behind the group from 0% to 100%. |

Each slider has its own **Reset** button. Opacity and blur follow the same set of windows even if you reorder the tabs.

## Settings

Tabbie shows release notes once after an update. Select **Changelog** in the settings header to read them again.

| Option | Choices |
| --- | --- |
| **Show group menu** | Adds a tab picker **Before tabs** or **Beside controls**. |
| **Collapse on focus loss** | Choose **Dalamud only**, **Game only**, or **Both** to control which outside clicks collapse the focused group. |
| **Show collapse button** | Adds a collapse button to the standalone Dalamud Settings window. |

## Compatibility

Tabbie supports floating tab groups in the main game viewport. Split layouts, embedded dockspaces, and windows on external viewports are unsupported. Some plugins disable docking or don’t expose a way to open secondary windows.

This build targets Dalamud API 15 and uses internal ImGui features. If you encounter a problem, include your Tabbie version, the windows involved, and the steps to reproduce it in your [issue report](https://github.com/AruteOwO/Tabbie/issues).
