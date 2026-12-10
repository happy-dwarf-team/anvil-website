---
title: Roadmap
description: What Anvil has, what is still open, and what is not planned.
---

This page is a plan, not a promise, and has no dates. Each release is on
[What's new](../../whats-new/). The delivery plan is in Anvil's
[design notes](https://github.com/happy-dwarf-team/anvil/blob/main/docs/design.md#22-delivery).

## What Anvil has

| Anvil | What came |
| --- | --- |
| 1.0 | Plugin API 2: game addresses checked before a plugin loads, settings, crash reports and safe mode, suspension of gameplay plugins in ironman and multiplayer, `anvil-game`, the SDK and the [plugin template](https://github.com/happy-dwarf-team/anvil-plugin-template) |
| 1.1 | The panel in the game |
| 1.2 | Anvil Manager |
| 1.3 | [Plugins from mods](../plugins-from-mods/) |
| 1.4 | The benchmark service for plugins |
| 1.5 | The [Benchmark tab](../benchmark/) |
| 1.6 | The game date for plugins and a [shorter `error.log`](../using-anvil/#a-shorter-errorlog) |
| 1.7 | The panel and the Manager in [French, German and Spanish](../using-anvil/#language); the GOG build 1.37.5.2 |
| 1.8 | A [badge in the main menu](../install/#check-that-anvil-runs) |
| 1.9 | The [**Catalog** tab](../install-plugins/#from-the-catalog-page); Chinese, Japanese and Korean with [Mei](../../plugins/mei/); a problem report to copy |
| 1.10 | The Manager finds and starts a GOG game and reads its own user folder; authors can [check symbols by digest](../plugins/manifest/#digests-instead-of-bytes) |
| 1.11 | Plugins can [read the campaign](../plugins/api/#the-world) and [open a window](../plugins/api/#windows) without game addresses; [`anvil port`](../plugins/manifest/#anvil-port) moves a plugin's addresses to a new game build; a clear notice [after an EU4 update](../using-anvil/#when-eu4-updates) |
| 1.12 | Once Anvil knows a new game build, [one notice names the plugins that wait for it](../using-anvil/#when-eu4-updates) and the badge comes back with an amber dot; [`anvil port`](../plugins/manifest/#anvil-port) takes the new build's id from Anvil's own list |
| 1.13 | The Manager can [add itself to the Start menu](../install/#install-with-anvil-manager) |
| 1.14 | The game [tells you about a newer Anvil](../using-anvil/#a-newer-anvil); the Manager says when [the game ran without Anvil](../troubleshooting/#if-anvil-does-not-run-at-all); the [Multiplayer notice](../multiplayer-ironman/#notices-in-the-game) can be closed; plugins can tell that a multiplayer game [went out of sync](../plugins/api/#out-of-sync) |
| 1.15 | The Manager reads the plugin list at start and shows [plugin updates](../install-plugins/#update-a-plugin) when the release check is on; the GOG build [1.37.5.0](../install/#on-gog); plugins can read modifiers, units and the selection from [the world](../plugins/api/#the-world) |
| 1.16 | The Manager [replaces EU4DLL or EU4 Unicode Patch](../install/#if-eu4dll-or-eu4-unicode-patch-is-installed) and keeps a backup; the panel and the Manager in [Polish](../using-anvil/#language), and the Manager in Chinese, Japanese or Korean from its first start; plugins can add [map modes](../plugins/api/#map-modes) and [script effects](../plugins/api/#script-effects-and-the-day-end); the safe [Rust crate](../plugins/api/#rust) |
| 1.17 | Plugins can post the unit panel's [commands](../plugins/api/#commands) and choose an event's option; the overlay no longer crashes the game at start with [DXVK in Fullscreen](../faq/#dxvk-and-fullscreen) |
| 1.18 | Plugins can have [keys of their own](../plugins/api/#keys) and a callback at [the end of each game day](../plugins/api/#script-effects-and-the-day-end) |
| 1.19 | Rust plugins can add [script effects](../plugins/api/#rust); an effect's tooltip line shows as the plugin wrote it, as a map mode's lines do |
| 1.20 | Plugins can read rulers, heirs, consorts, flags and variables from [the world](../plugins/api/#the-world); mods can ask with [`has_dlc`](../plugins/api/#script-effects-and-the-day-end) whether a plugin is on; modders can see the game's script errors in [a panel](../using-anvil/#the-script-errors-panel), and plugins read them through [`anvil-log-throttle.messages`](../plugins/api/#the-messages-of-the-games-logs) |
| 1.21 | Plugins can read the player's pending events, the yearly statistics of the game's graphs, timed modifiers and the province on screen from [the world](../plugins/api/#the-world); modders can see the flags, variables and timed modifiers of a province and its owner in [the inspector](../using-anvil/#the-inspector) |
| 1.22 | A plugin can bundle features as [modules](../plugins/manifest/#modules), each with its own switch in the Manager and its own [ironman and multiplayer](../multiplayer-ironman/#plugins-with-modules) rules; plugins can set the game speed, send units exploring and move them through [commands](../plugins/api/#commands), and read alliances, royal marriages, subjects, guarantees, military access, rivals and opinions from [the world](../plugins/api/#the-world); modders can time the game's triggers and effects by event, decision, modifier, church aspect or scripted trigger with the [script profiler](../using-anvil/) |
| 1.23 | Anvil Manager and the overlay share one [Plugins](../install-plugins/) page with each plugin's modules and settings; the Anvil panel can [restart the game](../using-anvil/#restarting-the-game); settings that change the game count in the [multiplayer code](../multiplayer-ironman/) and are locked during a multiplayer game; modders see the Context of a script error; plugin settings can belong to a [module](../plugins/manifest/#modules) |
| 1.24 | Each module is one line on the [Plugins](../install-plugins/) page that opens to its description and settings, with a switch that works on its own; yes/no settings are switches too; the Manager and [`anvil check --game`](../plugins/manifest/#anvil-check) show [what the next start will load](../install-plugins/#check-that-it-loaded) and what it does first, and the panel what changes from the next start; on Steam, **Play EU4** is off when Steam would [start another folder](../troubleshooting/#if-anvil-does-not-run-at-all); plugins can read the game speed, the pause and the game's own folder from [`anvil-game.game`](../plugins/api/#speed-pause-and-the-write-folder), the selected province and the province or unit under a point from [the world](../plugins/api/#the-world), and show their own [map mode](../plugins/api/#map-modes) |
| 1.25 | A [crash report](../troubleshooting/#crash-reports-and-safe-mode) lists notes from Anvil's plugins: the [script profiler](../using-anvil/#the-script-profiler) names the events, decisions and other script on the crashed game's stack, so a modded game's crash points to the mod; plugins can read the regions a fleet may explore and a province's triggered modifier keys from [the world](../plugins/api/#the-world) |
| 1.26 | Mods can add [map modes from text files](../plugins/map-mode-files/), with a legend beside the map; a [crash report](../troubleshooting/#crash-reports-and-safe-mode) names two crashes of the game itself: a province the map does not have, and a save with [more ideas in a group](../troubleshooting/#a-save-has-more-ideas-in-a-group-than-the-group-has) than the group has; a broken [`anvil.toml`](../using-anvil/#anvils-settings-file) loads no plugin instead of plugins you turned off; a damaged [approved copy](../plugins-from-mods/#special-cases) is made again; the Manager finishes an [interrupted replace](../install/#if-eu4dll-or-eu4-unicode-patch-is-installed) of EU4DLL; [`anvil check --game`](../plugins/manifest/#anvil-check) checks plugins against the Anvil installed in the folder |
| 1.27 | [Map mode files](../plugins/map-mode-files/) can colour provinces by local autonomy, devastation and trade power, and tell states from territories; plugins read the same values from [the world](../plugins/api/#the-world); a mod's map modes load whenever its plugins do, and a mistake in one file no longer hides the modes after it |
| 1.28 | Anvil's own plugins and examples state [digests instead of the game's bytes](../plugins/manifest/#digests-instead-of-bytes), and the SDK archive ships the tool that converts a `symbols.toml`; [`anvil check --dump-bytes`](../plugins/manifest/#anvil-check) writes a symbol's bytes from your own `eu4.exe` to a file you keep outside the plugin; a plugin may declare up to [128 modules](../plugins/manifest/); an [innermost function hook](../plugins/api/#chains) lets a plugin answer a whole function while other plugins' hooks of it still run first; a plugin's settings can follow the mods in the playset through profiles, and plugins read that [mod set](../plugins/api/#mod-set) |
| 1.29 | Anvil [updates itself](../install/#update-anvil) if you let it, keeps the version before, and goes back to it when the new one stops twice before the main menu; a notice tells what's new after an update; a [safe start](../troubleshooting/#crash-reports-and-safe-mode) goes by a journal of the last starts and leaves out only the plugins that crashed when it can tell, a start that ends before the main menu counts as failed unless Windows ended it, and a helper writes the crash dump from outside the game; your own [choices](../install-plugins/#settings-profiles) sit on top of a plugin's settings profile, and module switches move into the plugin's settings file; you can let [the team's list](../plugins-from-mods/#the-teams-list) approve the plugin versions it lists, and the Manager and the game warn about [withdrawn and harmful versions](../plugins-from-mods/#withdrawn-and-harmful-versions) and hold a harmful one; the Manager runs only a refused step [as administrator](../install/#install-with-anvil-manager); [`anvil.toml`](../using-anvil/#anvils-settings-file) warns about keys it does not know; the [multiplayer code](../multiplayer-ironman/#plugins-with-modules) covers Anvil's version and the plugins' files; [map mode files](../plugins/map-mode-files/#a-game-trigger) and plugins can [ask the game's own triggers](../plugins/api/#script-effects-and-the-day-end), and gameplay plugins read the world inside their effects and day end, run a mod's scripted effects and take effects with a block; plugins get countries, names, localised text, owner changes, saves, loads and peaces from [`anvil-game`](../plugins/api/#anvil-game), the game's [primitives](../plugins/api/#the-games-primitives) and panel [headings, checkboxes and columns](../plugins/api/#windows); authors get [`anvil load-test`](../plugins/manifest/#anvil-load-test) and [`anvil check --fill`](../plugins/manifest/#anvil-check), and a DLL is [bound to its `symbols.toml`](../plugins/manifest/#the-dll-and-its-symbolstoml) |

**Plugins for what older native patches did** are out: [Hamweard](../../plugins/hamweard/), back
to the main menu without a restart, building on EU4 Menu Patch
([#105](https://github.com/happy-dwarf-team/anvil/issues/105)), and [Mei](../../plugins/mei/),
Chinese, Japanese and Korean text with EU4 Unicode Patch's code
([#104](https://github.com/happy-dwarf-team/anvil/issues/104)).

## Still open

- **Game builds.** Steam 1.37.5 and GOG 1.37.5.2 and 1.37.5.0 are known (1.37.5.0 from 1.15,
  [#187](https://github.com/happy-dwarf-team/anvil/issues/187)). Other builds start without
  plugins that use game addresses.
- **Ironman and multiplayer.** Suspending gameplay plugins has been seen in a live ironman game,
  not yet in a live multiplayer session. One achievement has been earned in an ironman game with
  Anvil, none yet in a full campaign ([what was tested](../multiplayer-ironman/#what-has-not-been-tested)).
  The out-of-sync report of 1.14 has not seen a real desync yet, which takes two computers.
- **Bellows.** The first start after a reboot has not been measured with the plugin. The
  Benchmark tab shows the cold starts a series happens to contain, but cannot make one on demand.
- **Translations.** No native speaker has checked the French, German, Spanish, Chinese, Japanese
  and Korean texts of the panel and the Manager yet.
- **Tongs.** Pause and speed in a multiplayer game with a second player are not verified yet.
  Text fields, a French keyboard layout, clicks on the map and a minimized window were checked
  in the game in November 2026.

## Not scheduled

- The Microsoft Store and Epic builds of EU4 1.37.5.
- Changing a province's terrain during a campaign, and the map's look with it, so that a mod
  no longer has to draw over the map or add modifiers that only imitate a new terrain
  ([#258](https://github.com/happy-dwarf-team/anvil/issues/258)). An idea, not researched yet.
  Such a plugin changes the game, so Anvil would suspend it in ironman and multiplayer like
  other gameplay plugins.

## Not planned

- Code signing. Releases keep SHA-256 checksums and a build attestation instead
  ([#157](https://github.com/happy-dwarf-team/anvil/issues/157)).
- The native Linux and macOS builds of EU4, 32-bit, other Paradox games, and EU4 versions other
  than 1.37.5. The Windows game on Linux with Proton is another matter: Anvil runs there with
  one launch option ([FAQ](../faq/#linux-and-steam-deck)).
- Scripting languages inside plugins.

Ideas and requests go to the
[Anvil issues](https://github.com/happy-dwarf-team/anvil/issues/new/choose) or the issues of the
plugin.
