---
title: Install Anvil
description: Install, update and uninstall Anvil, the plugin loader for Europa Universalis IV.
---

Anvil loads plugins into Europa Universalis IV. It does not change `eu4.exe`, and
[uninstalling](#uninstall) puts the game back at once.

You need **EU4 1.37.5 for Windows (64-bit) from Steam**, or the **GOG build 1.37.5.2 or 1.37.5.0**
([On GOG](#on-gog)).

## Install with Anvil Manager

`AnvilManager.exe` installs Anvil and manages its plugins.

<span lang="zh-CN">简体中文说明：[安装 Anvil 和 Mei](../../zh-cn/install/)。</span>

1. Download `AnvilManager.exe` with the button on the [home page](../../), or from the
   [latest release](https://github.com/happy-dwarf-team/anvil/releases/latest).
2. Run it. If your browser or Windows warns about the file, see
   [below](#if-windows-warns-about-the-file).
3. The Manager finds the game through Steam or GOG. If it asks, click **Use** next to the
   game, or **Choose the folder...** and pick the folder that contains `eu4.exe`.
4. Click **Install Anvil**. It puts `version.dll`, an `anvil` folder and a copy of the Manager
   next to `eu4.exe`. From now on, start the Manager from the game folder: in Steam, right-click
   Europa Universalis IV → **Manage** → **Browse local files**; in GOG Galaxy, **Manage installation**
   → **Show folder**. **Add to the Start menu** on the **Overview** page (until Anvil 1.28: **Anvil**)
   saves you that walk. You can delete the file you downloaded.
5. [Add plugins](../install-plugins/). The **Catalog** page installs them with a click.
6. Start the game with **Play EU4**, or from Steam, GOG Galaxy or the Paradox launcher as usual.
7. [Check that Anvil runs](#check-that-anvil-runs).

You do not need administrator rights. If Windows refuses access to the game folder, the
Manager offers to start again as administrator. From Anvil 1.29 it offers **Retry as
administrator** instead: only that one step (an install, an approval, a saved setting and the
like) runs as administrator, in a copy of the Manager without a window, and the Manager you use
keeps your rights.

### If EU4DLL or EU4 Unicode Patch is installed

Both are a `version.dll` like Anvil, so they cannot run together. From Anvil 1.16 the Manager
names the patch it finds, and the button reads **Replace EU4DLL** (or **Replace EU4 Unicode
Patch**). It moves the patch's files, its `version.dll` included, to a new folder
`anvil-legacy-backup` in the game folder and installs Anvil. Other files in the patch's
`plugins` folder stay where they are, and the Manager lists them. From Anvil 1.26, if a replace
was interrupted (the Manager closed or the computer turned off), click the button again: it
finishes the replace and keeps everything in the same backup.
[Mei](../../plugins/mei/) shows the Chinese, Japanese or Korean text of your translation mod
instead.

If you install EU4DLL again later, as some translation mods' guides say, the Manager says that
it replaced Anvil; your plugins and settings are still in the `anvil` folder, and the same button
brings Anvil back.

A `version.dll` of another tool still needs **Replace the other version.dll** ticked; from
Anvil 1.16 it also goes to `anvil-legacy-backup` instead of being overwritten.

### If Windows warns about the file

Anvil's files are not code-signed, so Windows does not know them yet:

- **Your browser** may say that the file is not commonly downloaded. Choose to keep it.
- **Windows SmartScreen** may say "Windows protected your PC" on the first start. Choose
  **More info**, then **Run anyway**.

To check the file first, see [Check a download yourself](../safety/#check-a-download-yourself).
If your antivirus removes a file, see
[If your antivirus objects](../safety/#if-your-antivirus-objects).

## On GOG

Anvil and the plugins on the **Catalog** page run on both GOG builds of 1.37.5, 1.37.5.2 and
1.37.5.0 (from Anvil 1.15.0).

1. Check the build: GOG Galaxy can keep 1.37.5.0 or update to 1.37.5.2, and the Paradox launcher
   shows `v1.37.5.0` on both. The `game build:` line in `anvil/anvil.log` names the real one. On
   another GOG build the game starts, but plugins that use game addresses are skipped, and Anvil
   tells you what to do in GOG Galaxy.
2. Follow [Install with Anvil Manager](#install-with-anvil-manager). If the Manager asks for
   the folder, GOG Galaxy shows it under **Manage installation** → **Show folder**.
3. Get plugins from the **Catalog** page. The Steam Workshop does not reach a GOG game. For
   Mei's fonts see [its page](../../plugins/mei/).
4. Start the game from GOG Galaxy or the Paradox launcher. **Play EU4** opens the Paradox
   launcher, as GOG does: press **Play** there. On its first start the launcher shows Paradox's
   EULA before **Play**. That is the same without Anvil, and only you can accept it.

## On Linux with Proton

Anvil runs in the Windows game under Proton with one launch option. A team member plays and
develops with it on desktop Linux (Steam 1.37.5, Anvil 1.22 and 1.23). We have not tested it on
our own machines, nobody has tried the Steam Deck yet, and the Manager cannot start the game
there: see [Linux and Steam Deck](../faq/#linux-and-steam-deck).

1. In Steam, open EU4's **Properties** → **Compatibility**, tick **Force the use of a specific
   Steam Play compatibility tool** and pick a Proton version. Without it, Steam runs the native
   Linux build of EU4, which Anvil cannot load into.
2. Install Anvil [by hand](#install-by-hand): extract `anvil-windows-x64.zip` next to `eu4.exe`.
3. In **Properties** → **General** → **Launch options**, enter:

   ```
   WINEDLLOVERRIDES="version=n,b" %command%
   ```

   Without it, Proton uses its own `version.dll` and the game starts without Anvil. Write `n,b`,
   not only `n`: Anvil hands the game's calls on to the system's `version.dll`, which under
   Proton is Proton's own.
4. Start the game from Steam and [check that Anvil runs](#check-that-anvil-runs). If there is no
   badge and `anvil/anvil.log` was not written at this start, the launch option is missing or
   misspelled.
5. Install plugins [from the Steam Workshop](../install-plugins/#from-the-steam-workshop) and
   approve them in the Anvil panel, or [by hand](../install-plugins/#by-hand). Both work there.
   Bellows, Hamweard and Tongs worked in the team member's tests.

Start the game from Steam: the Manager's **Play EU4** does not start it under Proton.

## Check that Anvil runs

The game's main menu shows a small **Anvil** badge with its version on the left edge. Point at
it to see how many plugins loaded. Click it to open the
[Anvil panel](../using-anvil/#the-anvil-panel).

![The Anvil badge on the left edge of the game's main menu, with its tooltip: Anvil 1.23.0, 10 loaded, 0 failed, 0 skipped; click to open the Anvil panel, or press Ctrl+Shift+F12.](../../../assets/menu-badge.png)

No badge? See [Troubleshooting](../troubleshooting/).

## Update Anvil

From Anvil 1.29, Anvil updates itself if you let it. The first time, the Manager or the game asks
**How should Anvil update?**: **Update automatically**, **Only tell me** or **Never check**. When the
Anvil team pins a newer release, such as 1.30.0, the Manager's **Overview** shows it with its notes
and **Update to 1.30.0**, and the game shows a notice with **Update now**. Either one downloads that
release, checks its size and SHA-256 and installs it next to the version you run; with **Update
automatically** that happens without a click. A game that is running keeps the version it started
with, and the new one comes in at the next game start. Your plugins, their settings and
`anvil/anvil.toml` stay. The setting is described in [A newer Anvil](../using-anvil/#a-newer-anvil).

**The version before stays.** Anvil keeps the version you updated from in `anvil/versions`. If the
new one stops twice before the main menu, the next start goes back to the old one by itself and
says so ([If an update does not start](../troubleshooting/#if-an-update-does-not-start)). To go
back yourself, close the game and click **Go back to 1.29.0...** (the version you had) in the
**Installation** card on the Manager's **Overview**.

**From Anvil 1.28 or older**, download the newer `AnvilManager.exe`, run it and click **Update to
1.29.0** on its **Overview**. It moves Anvil to the new layout and replaces the Manager in the game
folder. Later updates come as described above. This first step keeps no version to go back to,
because 1.28 has no version folder of its own: to return to 1.28, run the `AnvilManager.exe` of
[that release](https://github.com/happy-dwarf-team/anvil/releases/tag/v1.28.0).

**Repair...** on the Manager's **Overview** (until 1.28: the **Anvil** page) puts back Anvil's own
files if one is missing or changed.

## Uninstall

With the Manager: on the **Overview** page (until Anvil 1.28: **Anvil**), click **Uninstall...**: it removes `version.dll`,
the standard plugins, `AnvilManager.exe` and its Start menu entry, and the game is vanilla at once. Your plugins,
their settings, crash reports and logs stay, so installing again brings everything back. Tick
**Remove my data too** to remove the whole `anvil` folder. If the Manager replaced
EU4DLL or another `version.dll`, tick **Restore … from the backup** to put it back. Saves made
with Mei may then show garbled text.

By hand: delete `version.dll`, `AnvilManager.exe` and the `anvil` folder, and the Start menu
entry if you added one. Nothing else was changed.

A plugin from the Steam Workshop does nothing without Anvil. To remove it too, unsubscribe
from it.

## Install by hand

If you prefer not to use the Manager:

1. Download `anvil-windows-x64.zip` from the
   [latest release](https://github.com/happy-dwarf-team/anvil/releases/latest).
2. Find the game folder, the one that contains `eu4.exe`. In Steam, right-click Europa
   Universalis IV → **Manage** → **Browse local files**.
3. Extract the archive into that folder. You should now see `version.dll`, `AnvilManager.exe`
   and an `anvil` folder next to `eu4.exe`.
4. Start the game as usual.

To update an Anvil installed by hand, from 1.29 on, let the Manager or the game do it
([Update Anvil](#update-anvil)). By hand: extract the newer archive over the old one, then delete
`anvil/versions/current.toml`, and the next start takes the newest version in `anvil/versions`.
If you skip that step, the game keeps starting the version that `current.toml` names. To move from
Anvil 1.28 or older to 1.29, use the Manager: it moves Anvil's own plugins into the version folder.
