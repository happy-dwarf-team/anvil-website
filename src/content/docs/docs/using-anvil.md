---
title: Using Anvil
description: Anvil Manager, the panel in the game, language, the shorter error.log, where Anvil keeps its files and its settings file.
---

You meet Anvil in two places: **Anvil Manager** outside the game and the **Anvil panel** inside
it. This page describes both, and where Anvil keeps its files.

## Anvil Manager

Start `AnvilManager.exe` from the game folder. Its pages are in the sidebar, under **Play EU4**;
in a narrow window the sidebar folds to icons.

| Page | What it does |
| --- | --- |
| **Overview** (until Anvil 1.28: **Anvil**) | Installs, updates, repairs and uninstalls Anvil. From 1.29 it also sets how Anvil updates, and goes back to the version before. |
| **Catalog** | Installs and updates the team's plugins with a click. |
| **Plugins** | Shows which plugins will load, in which order, and why one is skipped. Turns them on and off, allows the ones that offer it in ironman or multiplayer, removes them, and installs a zip. It also edits each plugin's and module's settings, and approves plugins that come with a mod, such as a Steam Workshop item (section **From mods**). |
| **Benchmark** | Measures how much faster a plugin makes the game start; see [Start-up benchmark](../benchmark/). |
| **Crashes** | Shows crash reports. |
| **Log** | Shows `anvil.log`, and copies a [problem report](../troubleshooting/#reporting-a-problem) for an issue. |
| **About** | Shows the versions. Until Anvil 1.28 it also turned the check for a newer Anvil on or off. |

While the game runs, the Manager only shows the state and changes nothing. From Anvil 1.14 it
also says when the game runs from another folder than the one Anvil is installed in, and when a
game ran without loading Anvil; both lead to
[If Anvil does not run at all](../troubleshooting/#if-anvil-does-not-run-at-all). It downloads only
what you click, apart from Anvil's own updates when you chose **Update automatically** (from Anvil
1.29). It asks once how Anvil should update ([A newer Anvil](#a-newer-anvil)); before 1.29 it asked
whether it may check GitHub for new releases. With any answer that checks, from Anvil 1.15 it also
reads the list of the team's plugins and marks the ones with an update; it downloads none of them by
itself. From 1.29 it reads the team's list of plugin versions with it, to warn about withdrawn
versions.

## A newer Anvil

From Anvil 1.29, the game and the Manager can update Anvil, and one choice counts for both. Set it
with **Updates** on the panel's **Plugins** tab (plugin `anvil-overlay`), or in the **Installation**
card on the Manager's **Overview**.

- **Ask** (the default) follows the Manager's choice. If the Manager has none, the main menu asks
  once, **How should Anvil update?**: **Update automatically**, **Only tell me** or **Never check**.
- **Tell me** checks once per start, in the background, when the game reaches its main menu. If
  the Anvil team pinned a newer release, a notice in the top right corner names it with a few lines
  of its notes, plus **Update now**, **Not now** and **Update automatically from now on**. **Update
  now** downloads the release with a bar and **Cancel**, checks it and installs it next to your
  version. "Anvil 1.30.0 is ready" means it starts with the next game start; the game you are
  playing keeps the version it loaded.
- **Automatic** checks the same way and installs a newer release without a click, for the next game
  start. It takes only a release the Anvil team signed, whose signature your Anvil checks itself.
  It updates Anvil and the plugins that come with it, never the plugins you installed.
- **Off** checks for no updates.

The first start after an update tells you once what's new.

**Your plugins.** With **Tell me** and **Automatic**, the same check also tells you in the game when
a plugin from the Manager's catalog has a new version. **Update at the next start** downloads it and
checks it, and it is in place the next time you start EU4; this game keeps the version it loaded.
**Not now** hides it until the next start. No plugin updates without that click.

**A version that isn't offered again.** The game and the Manager stop offering two versions until a
newer one is out: one you turned down with the Manager's **Not now** or **Go back**, and one Anvil
[went back from](../troubleshooting/#if-an-update-does-not-start). The Manager's **Check now**
offers them anyway. If the Anvil team withdraws a release you have not started yet, Anvil drops it
and keeps the version you run.

From 1.14 to 1.28, the game only told you about a newer release, with a link to its page, and you
ran the newer Manager yourself.

## What's new after an update

From Anvil 1.29, the first start after an update tells you what changed. A notice in the top right
corner, **What's new in Anvil 1.29.0**, lists the first lines of the release for players, then
each of your plugins that changed with its old and new version. **All changes** opens the panel's
**What's new** tab with every line.

- **Once per version.** Close the notice with **x** or `Esc`, or let it close by itself after the
  notification time; it does not come back for that version. Updates of plugins alone show as
  "2 plugins were updated".
- **Offline.** The lines come with Anvil and with each plugin that ships them, so nothing is
  downloaded.
- **Reading them again.** The panel's **What's new** tab keeps Anvil's last releases and the lines
  of your plugins' versions.
- **No notice** on a new install, after going back to an older version, or with notifications
  turned off on the panel's **Plugins** tab (plugin `anvil-overlay`). The tab still has the lines.

## The Anvil panel

Press `Ctrl+Shift+F12`, also during a game, or click the Anvil badge in the main menu. From Anvil
1.29 the badge also shows in the game's menu during a campaign (the one `Esc` opens), at the same
place. The panel shows the plugins' status, their settings, approvals of plugins from mods, what's
new, the crash report and the log.

The panel and the badge draw on the game's Direct3D 9 renderer. With OpenGL there is neither;
Anvil Manager shows the same information outside the game.

To hide the badge, turn off **Show Anvil in the game's menus** (up to Anvil 1.28: **Show Anvil in
the main menu**) on the panel's **Plugins** tab (plugin `anvil-overlay`). Up to Anvil 1.28 the
badge is only in the main menu, never in a game.

### Restarting the game

From Anvil 1.23 the panel has **Restart game...**, at the top of its **Plugins** tab. It asks first, then the game
closes and starts again through its own restart, the one **Back** on the country selection screen
does without Hamweard: the same `eu4.exe`, the same launch options and the same mods, and the
new start opens the main menu. Use it after a setting that applies at the next start, after you
change a mod's files, or before multiplayer once you have played a campaign.

- **In the menus** the game restarts at once.
- **In a campaign** the game leaves it as **Exit to Menu** does. An ironman campaign is saved
  first; any other loses its progress since your last save, and the panel says so before you
  confirm. With Hamweard the game returns to the main menu first and restarts from there.
- **In a multiplayer game** the button is off: leave the game first.

## Language

The Manager and the panel use the language EU4 is set to: English, French, German or Spanish.
Any other language shows English.

They also speak Simplified Chinese, Traditional Chinese, Japanese and Korean. EU4 has none of
these itself: a translation mod replaces its English text and [Mei](../../plugins/mei/) shows
it. So while Mei loads, the panel takes the language Steam is set to, or else the one Windows is
set to, when it is Chinese, Japanese or Korean. From Anvil 1.16 the Manager does so from its first
start, before Mei or Anvil is installed, so the install and the
[replacement of EU4DLL](../install/#if-eu4dll-or-eu4-unicode-patch-is-installed) are in your
language.

From Anvil 1.16 they also speak Polish when Steam is set to Polish. EU4 has no Polish of its own,
so this follows Steam, not the game.

To choose one of the nine yourself, use the setting **Language** (Anvil panel, **Plugins**,
`anvil-overlay`). For a test, the environment variable `ANVIL_LANGUAGE` (`en`, `fr`, `de`, `es`,
`zh-Hans`, `zh-Hant`, `ja`, `ko`, `pl`) wins over both.

`anvil.log` and `anvil check` stay in English, as do a plugin's name and, before Anvil 1.20,
its description and setting labels. From 1.20 a plugin can bring them in these languages
([translations](../plugins/manifest/#translations)); Anvil's own plugins and the Catalog page
do. From Anvil 1.29 the panel shows those texts in its own language, also when you chose one with
its **Language** setting; before, they came in the language Anvil started in. No native speaker
has checked the translations yet. Corrections are welcome in
an [Anvil issue](https://github.com/happy-dwarf-team/anvil/issues/new/choose).

## A shorter error.log

The standard plugin `anvil-log-throttle` keeps the game's `error.log` short. A line that repeats
is written 10 times and after that only counted. Every minute, and when the game closes the log,
a line gives the count:

```
[anvil-log-throttle] repeated <n> more times in the last <s> s: <text>
```

To get every line, for example while you debug a mod, turn on **Write every line** (`full_log`)
in the panel, or disable the plugin.

In a [lab test](https://github.com/happy-dwarf-team/anvil/issues/172) with script errors in
bursts of about 125,000 lines, `error.log` stayed at 161 KB after 12.6 minutes, against 61.9 MB
in 11.3 minutes without the plugin.

### The script errors panel

From Anvil 1.20 the same plugin can show the game's script errors in a window while you play,
for modders. Turn on **Script errors panel** (`panel`, off by default) in the overlay's Plugins
tab or in Anvil Manager. The window then opens with the main menu at each start, and once closed
it comes back from its switch above the list of the panel's **Plugins** tab.

It groups the messages by kind with their counts as they happen, not a minute later as in the
file. First come the few that name a file and line, which **Open in VS Code** and **Copy** take
you to. An undefined event target is one row, and **Find** looks for it, or for an unknown tag,
in the playset's files. The start-up noise of missing files comes last, folded into one item per
kind: in Anbennar that was 18,740 of 18,831 messages. **Show only new** and **Mark all seen**
help after you change a file and reload it.

From Anvil 1.23, when the game itself says what was running, the item shows it as **Context**:
the event (`province event '6033'`), the option that was chosen (`flavor_spiked_log.1.a`) or the
mission. For an event or an option, **Find** looks for it in `events/` with its `id =` or
`name =` first, and for a mission in `missions/`. The game writes a context only for event
triggers and options, on_action events and mission checks, not for decisions, casus belli, AI
checks or tooltips. In the lab's logs it was on 2 of 10 run-time script errors of Anbennar in
normal play and on 88 of 251 on a save of 1582, and on none of a base-game campaign.

In the lab on Steam 1.37.5 its counts matched `error.log` for all 159 messages of a base-game
campaign and all 18,760 of Anbennar's start-up. Not tried in the game yet: the buttons that open,
copy or find, turning the setting on while the game runs, and OpenGL, where nothing is drawn.
The panel's texts in languages other than English are drafts that native speakers have not
checked yet.

## The inspector

From Anvil 1.21 the standard plugin `anvil-inspector` shows modders what the game holds for the
province on screen, its owner and your country. Turn on **Inspector window** (`window`, off by
default) in the overlay's Plugins tab or in Anvil Manager. The window then opens at each start,
and once closed it comes back from its switch above the list of the panel's **Plugins** tab.

Open a province's view and the window lists, for the province, its owner and your country:

- the **flags** with the date each was set, a province's permanent ones included;
- the **variables** with their values, as scripts write them (`2.5`);
- the **timed modifiers** that `add_country_modifier` and its kin gave, by key, with their end
  date or *no end date*, and marked *hidden* or *ruler modifier*;
- for a country, the **ruler, heir and consort** with their skills and flags.

Each heading folds. The window reads the game when it opens, at a new date (at most once a
second), at another province view and with **Refresh**, and from scratch after you load a save.
It only reads, and with the setting off it does nothing at all.

In the lab on Steam 1.37.5 and GOG 1.37.5.2, every timed modifier, flag and variable it read
matched the save, for Russia in 1719 and for Verne in Anbennar. The game also keeps a few
modifiers it sets up itself, such as `world_port`, which the save leaves out; the window shows
them as the game holds them. Not tried in the game yet: the **Refresh** button and folding a
heading. The window's texts in languages other than English are drafts that native speakers
have not checked yet.

## The script profiler

From Anvil 1.22 the standard plugin `anvil-script-profiler` shows modders which triggers and
effects cost the game its time. It is installed with Anvil and does nothing until you start a
measurement: show **Script profiler** with its switch above the list of the Anvil panel's **Plugins** tab, load a game and
press **Start** (then **Stop**) or **Measure 30 days** (the number of days is the **Days to
measure** setting). The game runs slower while it measures: in the lab, 1.7% fewer days per
second on a base-game campaign and 1% on Anbennar at most, within the spread of the runs.

When the measurement ends the window lists the longest **triggers** and **effects**, each row an
event, event option (`#2`), decision, on_action, casus belli, triggered modifier, mission, church
aspect or scripted trigger with
the block's role there, such as `trigger`, `mean_time_to_happen`, `potential`, `allow`,
`ai_will_do` or `effect`. A row shows the total time, the calls, the mean and the longest single
run, which catches a rare option that takes tens of milliseconds at once. Blocks it cannot place,
such as the AI's own decision checks, are one row **No owner found**: on Anbennar 30% of the
trigger time, on a base-game campaign 23%. A third list, **Scripted triggers**, times every call
of a scripted trigger by its name, also inside an event's or a decision's trigger.

Every measurement is also written to `logs/script_profile_<date>_<time>.csv` in the game's user
folder, with every row. Loading a save, leaving to the menu or quitting the game ends a
measurement early; the file is still written and marked interrupted (on a quit only when the game
exits normally). It works in ironman and multiplayer, where it warns that it slows your game and
every player waits for the slowest.

From Anvil 1.25 the profiler also adds a note to Anvil's
[crash reports](../troubleshooting/#crash-reports-and-safe-mode): the events, decisions, on_actions
and other owners of script it finds on the crashed game's stack, with the block, such as
`decision form_germany: allow`. You do not need to start a measurement. Until a crash it costs
nothing. In the lab it named the event of a test mod's crash each time, on Steam 1.37.5; it was
not tried on the GOG builds.

In the lab on Steam 1.37.5 and GOG 1.37.5.2 and 1.37.5.0 it named the same events, decisions and casus belli
as the prototype did, for Russia in 1719 and for Verne in Anbennar, and a load and the menu's
**Exit Game** wrote their files marked interrupted. The scripted triggers list and the church
aspects were tried on all three builds (on Anbennar only on Steam), and on Steam the third hook
again cost no more than the spread of the runs. Not tried yet: ironman and multiplayer. The window's texts in languages other than English are drafts that
native speakers have not checked yet.

## When EU4 updates

Plugins declare the game code they rely on, and Anvil checks it against the running game before
it loads them. After an EU4 update, plugins whose code no longer matches are skipped and the game
starts normally until they are updated. Steam updates and **Verify integrity of game files** are
not affected, because `eu4.exe` is never modified.

The game tells you: one notice names the plugins that were not loaded and stays until you close
it, and the Manager shows the same warning. Both say why and what to do: switch back to 1.37.5
in Steam's Betas or GOG Galaxy, verify the game's files when `eu4.exe` was changed, or wait for
an Anvil update ([Why a plugin is skipped](../troubleshooting/#why-a-plugin-is-skipped)).
The badge in the main menu is gone until Anvil knows
the new build, because telling the menu apart needs game addresses too.

Anvil comes first, and each plugin follows with its own update. From Anvil 1.12, once Anvil knows
the build and a plugin does not yet, one notice names the plugins that wait for this game version,
and the badge is back with an amber dot. A plugin that needs one of them waits with it.

## Where things are

```
<game folder>/
  eu4.exe
  version.dll                    Anvil (from 1.29 its loader, which picks the version)
  AnvilManager.exe               installer and plugin manager
  anvil/
    anvil.toml                   optional settings
    anvil.log                    log of the last start
    crashes/                     crash reports of the last 10 crashes
    versions/current.toml        (from 1.29) which Anvil version starts, and the one kept to go back to
    versions/<version>/          (from 1.29) Anvil itself, with its standard plugins in plugins/,
                                 among them anvil-update, which updates Anvil from the game
    plugins/anvil-game/          standard plugins that ship with Anvil (until 1.28; from 1.29 in versions/<version>/plugins/)
    plugins/anvil-overlay/
    plugins/anvil-log-throttle/
    plugins/anvil-map/           (from 1.16) map modes of other plugins
    plugins/anvil-script/        (from 1.16) script effects and the day end of other plugins
    plugins/anvil-inspector/     (from 1.21) the inspector for modders
    plugins/anvil-script-profiler/ (from 1.22) the script profiler for modders
    plugins/<plugin-id>/         plugin manifest and DLL
    data/<plugin-id>/            files a plugin writes (caches), and your settings for it
    data/anvil/                  approved plugins from mods, kept benchmark reports; from 1.29
                                 the start journal and backups of settings files
    trust.toml                   your approvals of plugins from mods (from 1.29 also holds)
  anvil-legacy-backup/           EU4DLL or another version.dll the Manager replaced (from 1.16)
```

From 1.29, `anvil/versions` holds the version that starts and the one before it, to go back to.
It also keeps a version that waits for the next start, and, after Anvil
[went back](../troubleshooting/#if-an-update-does-not-start), the version it went back from, so
**Try again** can start it. Other versions are removed once a start has reached the main menu.

Keep `anvil-game` installed and enabled. It tells other plugins when the game is ready and when
a game session starts, and plugins that depend on it are skipped without it.

## Anvil's settings file

`anvil/anvil.toml` is optional. The Manager's **Plugins** page edits it for you.
From Anvil 1.26 a file that does not parse, or a list of the wrong type, loads no plugin until it
is fixed, and the log names the line: Anvil cannot tell then which plugins you turned off. From
1.29 a key Anvil does not know, or a value it does not understand, is a warning that names the
nearest key (`did you mean 'disabled_plugins'?`): in the log, in the panel with the start's
warnings, and in the Manager above its plugins.

```toml
enabled = true                # false starts the game without plugins
disabled_plugins = ["bellows"]
log_level = "info"            # "debug", "info", "warning" or "error"
allow_ironman = ["tongs"]     # plugins you allow in ironman
allow_multiplayer = []        # plugins you allow in multiplayer
disabled_modules = []         # from 1.22: modules kept off, as "<plugin>.<module>"
enabled_modules = []          # from 1.22: modules that are off by default and kept on
trusted_list = false          # from 1.29: Approve from the team's list
```

`log_level` sets how much `anvil/anvil.log` records; `debug` helps when you report a problem.
[Multiplayer, ironman and achievements](../multiplayer-ironman/) explains the two `allow_` lists.
From Anvil 1.22 a plugin can have modules: on the Manager's **Plugins** page each has a switch
under its plugin, and a module that changes the game has its own ironman and multiplayer
boxes. A change applies at the next start. From Anvil 1.23 the panel's **Plugins** tab has the same switches in the game, and says what the running game does with each module.
From Anvil 1.24 each module is one line with its name, short facts in grey (whether it changes
the game, how many settings it has and how many you changed) and a switch at the right. A click on
the line opens its description, where it runs and its settings; the switch works on its own. A
module whose settings you changed opens at first. The panel's **Plugins** tab also shows what
changes from the next start apart from what runs in this game.

From Anvil 1.29 the Manager and the panel write a module's switch to the plugin's own file,
`anvil/data/<plugin-id>/settings.toml`, not to `anvil.toml`. An entry of `disabled_modules` or
`enabled_modules`, written by hand, by a script or by an earlier Anvil, still counts and wins over
that file; when you switch that module in the Manager or the panel, the entry leaves `anvil.toml`.

When a plugin update replaces an old setting with a module's switch, the value you had saved
sets the switch. From Anvil 1.29 it counts where it is, as your own switch of that module in the
plugin's file; before 1.29 the first start of the new version moved it to `anvil.toml`.

### The first start of Anvil 1.29

The first start of Anvil 1.29 that loads plugins writes each plugin's settings file once in a new
format, marked `anvil-format = 2`, so that it can hold module switches. The values and switches
in effect stay the same. Before it replaces a file, Anvil copies it, and `anvil.toml` when
entries leave it, to `anvil/data/anvil/backup/<time>/`; the five newest backups are kept.
`anvil.log` has one line per plugin, `settings.toml is now format 2: …`. Entries of the module
lists stay in `anvil.toml`, except those Anvil 1.28 kept there as a copy of a
[settings profile](../install-plugins/#settings). A file that does not parse or cannot be read is
left as it is. Tried in the game on a test folder laid out as a 1.28 player's, in single player.

Going back to Anvil 1.28 after that: 1.28 still reads the values, but not the module switches
made in 1.29, so those modules follow `anvil.toml` and their defaults again, and a plugin with
settings profiles is on its profile without your own choices. When 1.28 saves a plugin's
settings, it writes the file without the 1.29 lines. To go back fully, install 1.28 and copy the
files of the backup folder back. A 1.29 Manager beside an older Anvil shows the settings but does
not change them until you update Anvil on its **Overview** page. The Manager's own **Go back to …**
does not offer 1.28, which has no folder in `anvil/versions`; you may delete that folder then.

The backup does not cover `anvil/trust.toml`, the file of your approvals of plugins from mods. Once
the team's list has approved a plugin there (`by = "list"`) or held a harmful version (a
`[[held]]` block), Anvil 1.28 cannot read the file and loads no plugin from a mod. Before you
start 1.28, delete those lines and each whole `[[held]]` block from the file, or delete the file
and approve the plugins again in the Manager. Read in the code of 1.28 and 1.29; not tried in
the game.
