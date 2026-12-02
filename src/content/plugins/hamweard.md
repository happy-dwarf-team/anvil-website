---
name: Hamweard
summary: Back to the main menu without restarting the game. Exit to Menu in a campaign and Back on the country selection screen return to the main menu in the same process.
tagline: Takes you from a campaign back to the main menu in seconds, without restarting the game.
repo: https://github.com/happy-dwarf-team/hamweard
status: released
gameBuilds: ['eu4-1.37.5-steam-win64', 'eu4-1.37.5.2-gog-win64', 'eu4-1.37.5.0-gog-win64']
affectsGameplay: false
order: 30
workshop: '3832650792'
manifestPath: plugin.toml
---

Without Hamweard, **Exit to Menu** in a campaign and **Back** on the country selection screen close
Europa Universalis IV and start it again. With it, both take you back to the main menu without a
restart.

## What you get

- **Exit to Menu** returns to the main menu in about 4 seconds in the lab: click it, confirm, then
  click **Quit** on the end-of-game screen.
- **Back** on the country selection screen does the same.
- **Continue game** points at your latest save, as after a restart.
- **Less memory lost in a long campaign.** Each time the game recalculates an overlord's
  modifiers, it makes one per subject and never frees the old ones: about 2 MB a year without mods
  and 4.8 MB with Anbennar, in the lab's heap trace. Hamweard frees them, with or without a return.

## Install

Hamweard needs [Anvil](../../docs/install/) 1.10 or newer; take the latest. The GOG build
1.37.5.0 needs Anvil 1.15 or newer.

[Install the plugin](../../docs/install-plugins/) any way you like. If you used the original EU4
Menu Patch, remove its DLL: both change the same code.

## Settings

Hamweard has no settings of its own. It works in ironman with nothing to allow. An
`allow_ironman` entry for it in [`anvil/anvil.toml`](../../docs/using-anvil/#anvils-settings-file)
does nothing.

## Restarting instead

Hold **Shift** on the click that leaves (**Quit** on the end-of-game screen, or **Back**), and the
game restarts as it does without the plugin, with the same launch options and mods. An ironman
campaign is saved first, as at every Exit to Menu. From Anvil 1.23 the Anvil panel's
[**Restart game**](../../docs/using-anvil/#restarting-the-game) does the same from any screen.

Restart:

- before multiplayer, after a campaign;
- after you change a mod's files: a return does not read them again;
- to get back the memory a return keeps.

## Limitations

- **A return does not change the simulation.** The next campaign starts in the same process, so
  whatever the game keeps outside a campaign would carry over. Hamweard puts it back on each
  return:
  - the game's shared "no heir", "no ruler" and "no consort" characters, which a mod event can
    change (Anbennar gives the "no heir" a culture);
  - the switches only the console or a tutorial turns on (`infinite_combat`, a fixed combat dice,
    `disable_dlc`, `run_year`, a tutorial's instant buildings and colonies);
  - the AI's army strength caches, which the AI army map mode (console `mapmode armyeval`) can fill.

  In the lab a new campaign after returns matched one from a fresh process, draw by draw and in
  the save: without mods, with Anbennar, after canals, after Random New World and on GOG
  ([Tested](#tested)). That covers the campaigns and mods tested, not every mod or a long game.
- **Canals and Random New World.** Both change the map, and the map outlives a campaign. Hamweard
  copies the map before the first such campaign and puts it back on a return. If it cannot, that
  return restarts the game. Random New World was tested on Steam without mods only.
- **A save clicked in the Single Player list.** If you click a save in the list and then start a
  new campaign from a bookmark or a date, the game skips two steps of a fresh start: it does not
  validate the history and does not name provinces after their owners. Hamweard runs both (not in
  a multiplayer lobby).
- **Multiplayer: no return.** In any multiplayer session, Exit to Menu and Back restart the game,
  as without the plugin. Hamweard checks that itself and stays loaded. Tested once on Steam with a
  host and a client, both with Hamweard: the game's usual out-of-sync check, which compares the
  random-number count and seed, reported nothing in about four months of game, a client who left
  and came back into the running campaign included. The test did not use `-hardoos`, which
  compares all 140 checksums of the game state.
- **Multiplayer after a campaign needs a restart.** A process that has played is not meant to go
  on to multiplayer. After a return the Multiplayer button does nothing, and its tooltip says why.
  Restart once: **Shift**+**Back** on the country selection screen, or **Restart game**.
- **Ironman works** on Steam and GOG, the save on leaving included. A new ironman campaign after a
  return says achievements can be earned, and one achievement was earned on Steam in such a
  campaign. An ironman save does not update Continue game, so load it from the Single Player list.
- **Mods: tested, not all of them.** Hamweard changes no game files, so the checksum stays the
  same. Anbennar with Proper 2K UI and a playset of ten interface and graphics mods ran without
  trouble. A mod that does something unusual when a campaign ends may behave differently.
- **Memory still grows with each return**, because the game's reset does not free all it read.
  When less than 1 GB of the system's commit limit is left, a return restarts the game instead. A
  return took as long after 40 in a row as at the start. In the lab:

  | Case | Growth per return |
  | --- | --- |
  | A row of returns, no mods | about 20 MB |
  | A row of returns, Anbennar | about 45 MB |
  | **Back**, no mods / Anbennar | about 8 MB / 5 MB |
  | After a Random New World campaign (Hamweard 1.7.1) | about 16 MB |
  | A save from 1719, no mods, after the first ten returns (20 returns in a row) | about 8 MB; the first ten also keep about 0.5 GB of freed heap space committed |

- **Not tested:** some message popups (an heir to name, a new colonial nation) and the Steam lobby
  clean-up with a lobby open.
- **Game builds:** EU4 1.37.5 on Steam and the GOG builds 1.37.5.2 and 1.37.5.0. On any other
  build Anvil does not load the plugin.

## Troubleshooting

Every return writes lines that start with `[hamweard]` to `anvil/anvil.log`. The log says when the
plugin chose a restart, and why. Each return's `world reset` line also gives the game's private
memory and the system's commit left after the reset, so a series of returns shows how much each
one kept.

| What you see | Why | What to do |
| --- | --- | --- |
| Exit to Menu or Back restarts the game | The plugin is not loaded | Open the Anvil panel (`Ctrl+Shift+F12`): is Hamweard loaded and approved? |
| The same, and the log says `the map could not be put back` | A canal or a Random New World map changed the map and the saved copy no longer fits it | Nothing to fix: a campaign does not start on the changed map, so the plugin restarts the game. |
| The same, and the log says `multiplayer` | A multiplayer session ends with a restart | Expected. |
| The same, and the log says `too little memory` | Less than 1 GB of the system's commit limit was left | Expected: the restart gives the memory back. |
| The same, and the log says `with Shift held` | Shift was down on the click that left | Expected: Shift asks for the game's own restart. Let go of Shift for a return. |
| Anvil refuses to load Hamweard | Another game build, or the original EU4 Menu Patch changed the same code | Use EU4 1.37.5 on Steam or GOG 1.37.5.2 or 1.37.5.0, and remove the Menu Patch DLL. |
| The Multiplayer button does nothing after a return | The process has played, and only a fresh one goes on to multiplayer | Restart once: **Shift**+**Back**, or **Restart game** in the Anvil panel (Anvil 1.23+). |
| Continue game does not show your ironman campaign | The game does not record ironman saves there | Load it from the Single Player list. |

A crash or anything odd after a return: open an
[issue](https://github.com/happy-dwarf-team/hamweard/issues) with `anvil/anvil.log` and
`Documents/Paradox Interactive/Europa Universalis IV/logs/error.log` from that sitting. A question,
or not sure it is a bug? Ask in `#help-and-bugs` on the team's
[Discord server](https://discord.happydwarf.dev/) with the Hamweard tag.

## Tested

All runs were in the lab on one development machine. The
[test record](https://github.com/happy-dwarf-team/hamweard/blob/main/docs/testing.md) has every run.
"Matched" means a new campaign with the same seed gave the same save as one from a fresh process,
apart from the campaign id.

| Date (2026) | Hamweard | Game and mods | Runs | Result |
| --- | --- | --- | --- | --- |
| 1–2 Nov | first builds | Steam, no mods | 12 campaigns in two processes, up to three years, with wars, battles and peace deals | no crash; each return 3.5 to 4 s |
| 3 Nov | first builds | GOG 1.37.5.2, no mods | 5 campaigns in one process, 7 returns | no crash; each return 4.0 to 4.5 s |
| 4 Nov | 1.1.0 (release) | Steam and GOG; Anbennar | 66 returns in eight game runs: new games, saves and loads after a return, changing country, naval battles, the Game Browser, ironman | no crash; Anbennar returns 5.5 to 6.6 s |
| 4 Nov | 1.1.2 | Steam and GOG, no mods | the same seed in a fresh process and after returns | matched, byte by byte |
| 4 Nov | 1.1.2 | Steam | the achievement list: 27 returns in one process | no restart, no crash; an ironman save loaded afterwards had its 52 achievements |
| 5 Nov | not recorded | Steam and GOG; Anbennar; a 1719 save with canals | the same seed after returns | matched |
| 5 Nov | not recorded | Steam and GOG | ironman with no `anvil.toml` entry | no warning, achievements can be earned, no restart; on GOG the achievement check ran on all 175 achievements |
| 6 Nov | 1.1.3 and fixes | Steam: no mods, Anbennar, Anbennar in ironman, Warhammer Fantasy Universalis; GOG | 40, 7, 3, 4 and 16 returns in one process; the end of the game in 1821 from a 64.5 MB save | matched; the Random New World and custom nation bugs found here are fixed |
| 6 Nov | not recorded | Steam, host and client | a multiplayer campaign of about four months | no out-of-sync report |
| 9 Nov | 1.3.1 | Steam, Anbennar; GOG 1.37.5.2, no mods | 33 returns in a row on each, new and loaded campaigns, heap tracer | no crash; matched |
| 10 Nov | 1.3.2 | Steam: base game and Anbennar | a year of play under a heap tracer; saves at day 0, 10 and 30 | no crash; `error.log` had the same lines as without Hamweard |
| 11 Nov | 1.3.3 | Steam, Anbennar; GOG 1.37.5.2, no mods | a campaign after 2 returns (Anbennar, twice) and after 6 (GOG) | the random log equal for 10 days (Anbennar); matched after 30 days (GOG) |
| 21–22 Nov | 1.7.0 | Steam: no mods (1444, a 1719 save, an 1821 save), Anbennar, Random New World, canals; GOG 1.37.5.2 | the reset oracle: a fresh process against one after three returns, 60 days, the random log day by day and the save line by line | all seven passed, also with the center-of-trade and save-load fixes |

## Credits and the name

Hamweard builds on the research and code of
[EU4 Menu Patch](https://github.com/YozoraTempest/EU4-Menu-Patch) by VulonLok (MIT): how to
return to the menu without a restart, the clean-up sequence and the game's offsets. Thank you!
Hamweard runs on Anvil instead of an EU4DLL-style loader, and also destroys the windows each
campaign leaves in the interface, which made a later campaign crash in the lab.

*Hāmweard* is Old English for "homeward": back from a campaign to the main menu as if back home.
