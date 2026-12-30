---
title: Install, update and remove plugins
description: Add plugins to Anvil, check that they loaded, change their settings, update and remove them.
---

[Install Anvil](../install/) first. Then pick one of these ways. If you are not sure, use the
**Catalog** page.

| Way | Works on | To update |
| --- | --- | --- |
| [**Catalog** page of the Manager](#from-the-catalog-page) | Steam, GOG | Click **Update** |
| [Steam Workshop](#from-the-steam-workshop) | Steam | Comes with the mod; approve each new version |
| [A zip, with the Manager](#from-a-zip) | Steam, GOG | Install the newer zip |
| [By hand](#by-hand) | Steam, GOG | Replace the folder |

A plugin is native code that runs inside the game with your rights, like any program. Install
plugins only from authors you trust.

Each [plugin's page](../../plugins/) shows **Requires** (the Anvil version it needs) and **Game
builds**. On another game build Anvil skips the plugin and the game starts normally.

## From the Catalog page

The **Catalog** page of `AnvilManager.exe` lists the team's plugins:
[Bellows](../../plugins/bellows/), [Tongs](../../plugins/tongs/),
[Hamweard](../../plugins/hamweard/), [Mei](../../plugins/mei/) and [Hoard](../../plugins/hoard/).
It needs Anvil 1.9 or newer.

1. Click **Install** next to the plugin. The Manager names the file, its size and the GitHub
   repository it comes from.
2. Click **Download**. The Manager installs nothing unless the file's SHA-256 equals the one in
   the list. From Anvil 1.29 it also refuses a version that the team
   [withdrew](../plugins-from-mods/#withdrawn-and-harmful-versions).
3. It shows the plugin's details. Click **Install** again.

When a newer release is listed than the one you have, the button says **Update**. The list comes
with the Manager; **Get the current list** fetches the newest one from GitHub. From Anvil 1.15, if
you agreed that Anvil checks GitHub for new releases, the Manager also reads the list when it
starts: a number beside **Catalog** then shows how many of your plugins have an update, and the
**Plugins** page names the new version. A plugin is still downloaded only
when you click.

## From the Steam Workshop

1. Subscribe to the plugin's Workshop item, and enable the mod in your playset in the Paradox
   launcher. A plugin's page links its item.
2. Start the game. A notice says that a plugin waits for your approval. Open the Anvil panel
   (`Ctrl+Shift+F12`), select the plugin under **From mods** on the **Plugins** tab and approve
   it. You can also do this before playing, on the **Plugins** page of `AnvilManager.exe`.
3. Start the game again: the plugin loads from then on.

Anvil asks again after every update of the mod. Until then the version you approved keeps
working. [Plugins from mods](../plugins-from-mods/) says why. From Anvil 1.29 you can let
[the team's list](../plugins-from-mods/#the-teams-list) approve the versions it lists, such as the
team's own plugins, for you.

The Workshop cannot install Anvil itself, so install Anvil first. It does not reach a GOG game
either; there, use the **Catalog** page.

## From a zip

1. Download the plugin's archive, for example `bellows-windows-x64.zip`, with the button on its
   page.
2. In `AnvilManager.exe`, open the **Plugins** page and click **Install a plugin from a zip…**, or
   drop the zip on the window.
3. The Manager checks the plugin against your game. It shows the name, version, authors, whether
   the plugin changes gameplay, any problems, and whether Anvil would skip it. From Anvil 1.29 it
   also says where the files come from, as the [approval prompt](../plugins-from-mods/#why-approval)
   of a plugin from a mod does.
4. Click **Install**. The plugin goes to `anvil/plugins/<plugin-id>/`.

## By hand

1. Download the plugin's archive, for example `bellows-windows-x64.zip`, with the button on its
   page.
2. Extract it into `anvil/plugins/` in the game folder. It contains one folder named after the
   plugin, so you get:

   ```
   <game folder>/anvil/plugins/bellows/
     plugin.toml
     bellows.dll
   ```

3. Start the game as usual.

To check a file before you install it, see
[Check a download yourself](../safety/#check-a-download-yourself).

## Check that it loaded

In the game's main menu, point at the **Anvil** badge to see how many plugins loaded. The
Manager's **Plugins** page shows the same without starting the game, and why a plugin is skipped.
From Anvil 1.24 it shows each plugin as the next start will load it, with a note when that start
would be in [safe mode](../troubleshooting/#crash-reports-and-safe-mode) and one for what it does
first, such as making the approved copy of a [plugin from a mod](../plugins-from-mods/).

For details, open `anvil/anvil.log` after the start. A loaded plugin has a line with its id,
version and `loaded`:

```
bellows 1.2.0: loaded (early, …)
```

A plugin that was not loaded has `skipped —` and the reason; see
[Troubleshooting](../troubleshooting/).

The line that starts with `game build:` shows which game build Anvil detected. `unknown` means a
build no plugin knows yet, for example after an EU4 update.

## Settings

Change a plugin's settings on the **Plugins** page of the Manager, or in the Anvil panel in the
game. The plugin's page describes them.

By hand: `anvil/data/<plugin-id>/settings.toml` holds only your own choices: the values you
changed and, from Anvil 1.29, the switches of the plugin's modules. Everything else comes from the
plugin itself. Edit it only while the game is closed. The first start of 1.29 writes it in a new
format, with a backup: see [The first start of Anvil 1.29](../using-anvil/#the-first-start-of-anvil-129).

From Anvil 1.29 a settings file that cannot be read or does not parse is never saved over: the
plugin runs with its profile's values or its defaults, and what `anvil.toml` sets, with a warning, and a change in the panel
is not saved. Names the plugin does not know stay in the file. The Manager does not save over a file that the
game, another Manager or an editor saved after it read it: it shows the saved values, and you
make the change again.

### Settings profiles

From Anvil 1.28 a plugin can bring settings profiles, sets of values for certain mods.
**Automatic** picks the profile for the mods you have enabled, and you can pick one yourself.
From Anvil 1.29 a change of your own goes on top of the profile instead of copying it:

- The setting says **changed by you**, with the profile's value (or the default) beside it, and
  **Reset** gives that value back. A setting or a module that the profile sets says so, as in
  **set by Default** or **on by Default**.
- The selector shows **Custom**, with a line such as "Custom: your own choices. They differ from
  Automatic (Default) in 3 places."
- Everything you did not change follows the profile, also when an update of the plugin changes the
  profile or Automatic picks another one for your mods.
- Choosing **Automatic** or a profile sets your own choices aside, and choosing **Custom** brings
  them back.

When an update of a plugin brings a profile selector, the values and switches you had stay in
effect, as your own choices on Automatic.

## Update a plugin

- **From the Catalog page:** click **Update**. If Anvil does not check for updates, click **Get the
  current list** first; otherwise the Manager compares your plugins with the list it came with.
- **In the game** (from Anvil 1.29): when a plugin from the catalog has a new version, a notice in
  the main menu offers **Update at the next start**, if Anvil may check for updates.
- **From the Workshop:** the mod updates by itself. Approve the new version in the panel or the
  Manager, or let the team's list approve it (Anvil 1.29).
- **From a zip:** install the new zip with the Manager. It replaces the old version.
- **By hand:** delete the plugin's folder in `anvil/plugins/`, then extract the new archive.

Your settings in `anvil/data/<plugin-id>/` stay. Read the plugin's page first: it lists the rare
cases that need more, such as a renamed plugin.

## Turn a plugin off or remove it

- **Off for now:** untick it on the Manager's **Plugins** page. By hand, add its id to
  `disabled_plugins` in [`anvil/anvil.toml`](../using-anvil/#anvils-settings-file). The panel's
  **Plugins** tab does the same in the game, but it does not turn off `anvil-overlay` or
  `anvil-game`, which the panel needs: turn those off in the Manager.
- **Remove:** click **Remove** on the Manager's **Plugins** page, or delete its folder in `anvil/plugins/`.
  Its settings in `anvil/data/<plugin-id>/` stay; delete that folder too if you do not want them.
- **From a mod:** disable the mod in the launcher, unsubscribe from it, or revoke its approval in
  the panel or the Manager.
