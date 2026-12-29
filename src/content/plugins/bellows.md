---
name: Bellows
summary: Faster Europa Universalis IV start-up, simulation and saves. Makes the game start and run faster without changing game files or rules.
tagline: Makes the game start faster and the years pass sooner, without changing game files or the rules of the game.
repo: https://github.com/happy-dwarf-team/bellows
status: released
gameBuilds: ['eu4-1.37.5-steam-win64', 'eu4-1.37.5.2-gog-win64', 'eu4-1.37.5.0-gog-win64']
affectsGameplay: false
order: 10
workshop: '3823747170'
highlight:
  label: Start to the main menu, 10 mods
  before: 41 s
  after: 13 s
---

Bellows makes Europa Universalis IV start faster and the years pass sooner. It changes no game
files and no rule of the game: it does the same work with less waiting. Formerly EU4 Startup Boost.

## What you get

All numbers are from one lab computer; yours will differ. [Tested and measured](#tested-and-measured)
has the conditions, and you can [measure your own](#measure-your-own).

- **A faster start.** About 13 seconds instead of 41 to the main menu with 10 mods, and 22 instead
  of 85 with Anbennar (warm starts, not the first after a reboot).
- **Years pass sooner at speed 5.** Bellows 3.0 plays 41 to 49 % more days a second than 2.2 on the
  base game, and 132 % more with Meiou and Taxes 3.0. Bellows 1.4 already took about 17 seconds for
  the year 1720 instead of 27.
- **Faster loading.** "Continue" of a 64.5 MB text save took about 9 seconds instead of 11.
- **Slightly faster autosaves** when saves are compressed.
- **The same game.** Each module is written to give the game's own answers. Most also compare a
  sample of them with the game's code while you play, and after a difference go back to the
  game's code. A few were compared only in tests ([which](https://github.com/happy-dwarf-team/bellows/blob/main/docs/design.md#4-correctness-safeguards-d)).

## Install

Bellows needs [Anvil](../../docs/install/) 1.29 or newer, and Anvil's standard plugin
`anvil-game`, which comes with Anvil. Bellows 2.0 to 2.2 run on Anvil from 1.23. An older
Anvil skips Bellows and writes the reason to `anvil/anvil.log`.

[Install the plugin](../../docs/install-plugins/) from Anvil Manager, the Steam Workshop or the
release zip. There is nothing to set up.

The first start on a new mod set learns which files that set needs. The full gain comes from the
second start.

## Settings

You do not need to change anything. The numbers on this page are with the default settings.

### Turn a module on or off

Each feature is one [module](#modules) with one switch. Tick or untick it under Bellows on the
**Plugins** page of Anvil Manager, or in the Anvil panel (Ctrl+Shift+F12). By hand, name the
module as `bellows.<module>` in `anvil/anvil.toml`:

```toml
disabled_modules = ["bellows.frame_pacing"]   # on by default, turned off
enabled_modules = ["bellows.govname_select"]  # off in the Default profile, turned on
```

A module that is off runs no code. The choice applies at the next start.

### Module options

A few modules have options, shown under the module:

| Module | Setting | Default | Values |
| --- | --- | --- | --- |
| Faster memory allocator | `mimalloc_scope` | `menu` | `menu`: until the main menu, then the Windows heap. `session`: the whole session, which made the simulation about 5% slower in the lab |
| RAM prefetch | `ram_prefetch_budget_mb` | 1024 | 64–8192 MB of memory for reading ahead during start-up |
| Frame pacing at speed 5 | `frame_pacing_interval_ms` | 100 | 0–1000 ms between frames at speed 5. 0, or any value up to the game's 50 ms, keeps the game's own interval |
| Frame pacing at speed 5 | `frame_pacing_input` | `draw` | `draw`: a frame at once when you press a key or click. `wait`: wait for the interval |
| Modifier merge index | `modifier_merge_dense` | `false` | Adds whole modifier lists eight entries at a time. Both profiles turn it on |
| Port table | `border_distance_pairs` | `false` | Works out each pair of countries' border distance once when a save loads. Both profiles turn it on |
| Save compression | `save_compress_threads` | `false` | `true` compresses large saves on several threads. The save is valid and its contents are the game's, but its compressed bytes differ. Both profiles turn it on |

Every option applies at the next start, except the two of frame pacing: changed in the Anvil panel
while frame pacing is on, they apply at once.

By hand, put one line per changed value in `anvil/data/bellows/settings.toml`:

```toml
ram_prefetch_budget_mb = 2048
save_compress_threads = true
```

For one start, an environment variable `ANVIL_BELLOWS_<NAME>` overrides a setting, for example
`ANVIL_BELLOWS_RAM_PREFETCH_BUDGET_MB=2048`. Anvil logs each override.
[`settings.toml`](https://github.com/happy-dwarf-team/bellows/blob/main/plugin/settings.toml)
lists every setting with its description.

### Settings profiles

The first setting, **Settings profile** (`profile`), picks which modules and values apply:

| Profile | Picked for | Turns on, besides the modules on by default |
| --- | --- | --- |
| Automatic (`auto`, the default) | — | The profile made for a mod in your playset, else Default. Anvil Manager and the panel show which one it chose and why |
| Default (`default`) | The base game and every mod without a profile of its own | `text_lexer`, `loc_index`, `fixed_read`, `checksum_defer`, `never_throttle`, `conquer_scan`, `diplo_scan`, `relation_month`, `month_loops`, `modifier_reset_once`, `modifier_reset_in_place`, `is_number`, `ets_lookup`, `country_flag_scan`, `timed_modifier_skip`, `fleet_reach`, `parfor_pool`, `favors_scan`, `trade_power_skip`, `cannon_merge`, `army_power_memo`, `main_affinity`, `unit_name_index`, `modifier_add_calc_once`, `separatism_end`, `land_maintenance`, `core_expiry`, `trade_access`, `province_view_leak`, `knowledge_index`, `threat_table`, `variable_write`, `save_checksum`, `save_inflate`, `save_wake`, `transfer_read`, `save_parallel`; the values `border_distance_pairs`, `border_distance_scan`, `modifier_merge_dense`, `save_compress_threads`, `save_parallel_ahead` |
| M&T 3.0 (`mt3`) | Meiou and Taxes 3.x (Workshop item 2630437525) | Default's except `favors_scan` and `cannon_merge`, plus `govname_select`, `trigger_switch_cache`, `province_flag_index`, `province_modifier_heap`, `variable_read`, `variable_op`, `building_modifier_share`, `stage_units`; also the values `province_flag_test`, `variable_write_threads`, `mimalloc_scope`, `army_route_walk` |
| Custom (`custom`) | — | Your own choices |

- What you change yourself stays in effect on top of the profile, marked "changed by you", and the
  profile then reads Custom.
- A mod gets a profile of its own only when a module or value should differ from Default for it.

Before the release, check games compared the modules' answers with the game's own code and found no
difference. A few modules have no answer to compare, such as `never_throttle`, which only changes how
long a minimized game waits.

### Languages

The Anvil panel and Anvil Manager show the settings' labels and descriptions in French, German,
Spanish, Simplified and Traditional Chinese, Japanese, Korean and Polish. Native speakers have not
checked these translations yet; send a correction in an
[issue](https://github.com/happy-dwarf-team/bellows/issues/new/choose) or a pull request to
[`plugin/translations/`](https://github.com/happy-dwarf-team/bellows/tree/main/plugin/translations).

### What stays the same in every 3.x release

A `settings.toml` and an `anvil.toml` written for Bellows 3.0 mean the same in every later 3.x
release. These keep their names, ranges and meaning:

- every module id (`bellows.<module>`);
- `mimalloc_scope`, `ram_prefetch_budget_mb`, `frame_pacing_interval_ms`, `frame_pacing_input`
  and `save_compress_threads`;
- `profile` and the profile ids `default` and `mt3`;
- the oldest Anvil Bellows needs, 1.29.

A release that changes one of these is a new major version. A minor release can still change a
module's default, what a profile turns on, and which mods a profile is for; the changelog says so.
The Diagnostics module's settings, the lines Bellows writes to `anvil/anvil.log`, its Benchmark
fields and its `.tsv` files can change in any release.

## Modules

The groups only set the order in Anvil Manager. **Default** says when a module is on:

- **on**: on unless you turn it off;
- **profiles**: turned on by both settings profiles (Default and M&T 3.0);
- **M&T 3.0**: turned on by the M&T 3.0 profile only;
- **off**: off until you turn it on.

**Default** alone means the Default profile only. Modules marked **3.0** are new in Bellows 3.0. The lab numbers below are medians from one computer; the conditions
are under [Tested and measured](#tested-and-measured).

### Start-up

| Module | Default | What it does |
| --- | --- | --- |
| **Faster memory allocator** (`mimalloc`) | on | A faster memory allocator (mimalloc) for the game until the main menu. Later allocations use the Windows heap |
| **File warm-up** (`open_warmup`) | on | Opens the files the game will need ahead of it, on parallel threads, from a list learned per mod set. Meant for the first start after a reboot, which has not been measured with the plugin |
| **RAM prefetch** (`ram_prefetch`) | on | Reads and unpacks the DLC archive members the game will need into memory on worker threads, learned per mod set |
| **Path check cache** (`verifypath_listing`) | on | Answers the game's file path checks from folder listings until the main menu is up |
| **Lookups from listings** (`listing_lookup`) | on | When the game looks for a file again in each mod folder, or tries to open one that is not there, answers from the folder listings. The game still opens every existing file. Needs Path check cache. Lab: 3.2 s off the start of Anbennar, nothing measurable on the base game |
| **File existence index** (`exists_index`) | on | Answers the modifier icons' "does this file exist?" check |
| **Trigger profile lookup** (`trigger_intern`) | on | Looks up each trigger in the game's trigger profile through an index at the end of loading. Lab: 0.4 s instead of 0.6 s |
| **Parameter substitution** (`metascript_subst`) | on | Fills `$parameter$` placeholders in scripted effects and triggers in one pass |
| **Conditional blocks** (`metascript_blocks`) | on | Resolves `[[parameter] ...]` blocks in one pass. Lab: about 10 s of Anbennar's start |
| **Keyword cache** (`token_dict_cache`) | on | Caches the script reader's keyword lookups. Lab: about 0.4 s |
| **Script reader** (`text_lexer`), 3.0 | profiles | Reads script files and saves straight from memory. The tokens are the same |
| **Localisation index** (`loc_index`), 3.0 | profiles | Finds a localisation key that a mod defines again through an index instead of walking the whole table. The table and the collision report are the same. Lab: Europa Expanded: Renewed started in 40.9 s instead of 62.4 s |

### Loading

| Module | Default | What it does |
| --- | --- | --- |
| **Dated lists while loading** (`history_add`) | on | Adds a dated history entry without first walking the whole list. The list is the same. The gain grows with the list: 0.5 s of "Continue" with the lab's 10 mods, almost nothing on the base game |
| **Number reading** (`fixed_read`), 3.0 | profiles | Reads plain decimal numbers such as `1124.689` in scripts and saves without the C runtime's slow parser. Anything else still goes to the game's code. The values are the same. Matters most for the saves of big mods |
| **Checksum after the databases** (`checksum_defer`) | profiles | Starts the version checksum (the code next to the version on the main menu) after the databases load, instead of alongside them. The same checksum, ready before the main menu. Lab: about 1 s off the start of Anbennar, nothing on the base game |
| **Path checks after start-up** (`verifypath_session`) | on | Keeps the path check cache answering after the main menu is up, so a save loads sooner. A listing is read again once it is 30 s old. Needs Path check cache. Lab: "Continue" of a 64.5 MB save in 6.79 s instead of 8.55 s |

### Simulation

| Module | Default | What it does |
| --- | --- | --- |
| **Country range check** (`range_witness`) | on | Answers the country range check from the province that was in range last time, instead of walking all the country's provinces again. Lab: the year 1720 in 20.6 s instead of 27.6 s |
| **Frame pacing at speed 5** (`frame_pacing`) | on | At speed 5, while you do nothing, draws frames inside the daily tick every 100 ms instead of every 50 ms, and at once when you press a key or click. The map redraws about 16 instead of 22 times a second. Lab: the year 1445 of Anbennar in 48.42 s instead of 55.42 s |
| **Online service pacing** (`pops_pacing`) | on | At speed 5 in single player, runs the game's Paradox online-service callbacks every 500 ms instead of twice a frame. Lab: about 1 s less waiting per game year |
| **Full speed while minimized** (`never_throttle`) | profiles | While a single-player game runs at speed 5 minimized, skips the game's 100 ms wait per frame. A minimized year takes 40–60% less time and uses more processor (about 1.15 cores instead of 0.5–0.7). A visible window does not change |
| **Modifier merge index** (`modifier_merge`) | on | Adds large modifier lists (a country's modifiers to each of its units) through an index instead of a scan. Lab: the year 1720 in 19.45 s instead of 20.64 s |
| **Port table** (`port_table`) | on | Builds a country's nearest-port table from one list of its ports, and finds which trade nodes lie downstream of another without walking a node twice. The table, distances and answers are the game's |
| **Province modifier view** (`province_modifier_view`) | on | Reads one value from a province's modifiers in place instead of copying the whole list |
| **AI army search memo** (`army_search_memo`) | on | In the AI's daily search for each army, works out once whether it ignores forts' zones of control and what its speed modifier is. Also estimates travel times and rates naval bases with less arithmetic. The answers are the game's |
| **AI conquest list scan** (`conquer_scan`) | profiles | Builds the AI's daily list of provinces worth conquering from the land provinces only, on one thread or the game's worker pool. The list is the game's. Lab, by the module's own clocks: about 1 s less a game year on Anbennar |
| **Diplomacy change scan** (`diplo_scan`) | profiles | Skips a country's daily check of its relations for changes when nothing in its diplomacy changed. Lab, by the module's own clocks: about 0.9 s less a game year on Anbennar, 0.1 s on the base game |
| **Monthly relation updates** (`relation_month`), 3.0 | profiles | Leaves out a monthly relation update (truce, spy network, timed opinions, reparations) only when the game's own tests show it would change nothing. Lab: the 1st of each month about 3% faster on Anbennar |
| **Empty monthly loops** (`month_loops`), 3.0 | profiles | In the monthly update, skips two loops over every country when the list they search is empty, and makes a third loop's copies with one read of each country's tag. The results are the game's. Lab, Europa Expanded: Renewed: the monthly update's last loops in about half the time |
| **Single modifier reset** (`modifier_reset_once`), 3.0 | profiles | Empties a country's modifier list once per recalculation instead of twice when nothing touched it in between. A few µs per recalculation; no gain in days per second is claimed |
| **Province modifier memory** (`province_modifier_heap`), 3.0 | M&T 3.0 | Runs a province's modifier recalculation with memory from mimalloc, the faster allocator Bellows uses until the main menu; needs `mimalloc` on. The results are the game's. Lab, Meiou and Taxes: the recalculation 16% faster |
| **Province flag index** (`province_flag_index`), 3.0 | M&T 3.0 | An `every_province`, `any_province` or `random_province` whose limit starts with `has_province_flag` visits only the provinces that may hold the flag, in the game's order |
| **Script variable read** (`variable_read`), 3.0 | M&T 3.0 | Reads a script variable without the two small heap lists the game builds for every read. Lab, Meiou and Taxes: 2 January 1360 in 8.29 s instead of 12.74 s |
| **Number test** (`is_number`), 3.0 | profiles | Tells whether a value `export_to_variable` exports is a number in one pass over the text, instead of building a regular expression for every call. Lab, Meiou and Taxes: 397 days from 1512 in 54.77 s instead of 55.95 s |
| **Per-thread slot lookup** (`ets_lookup`), 3.0 | profiles | Finds a thread's own counters without the game's call into `tbb.dll`. Matters for mods with many modifier and variable reads |
| **Timed modifier check skip** (`timed_modifier_skip`), 3.0 | profiles | Skips a province's daily check for ended timed modifiers while none of them can have ended yet. Lab, Meiou and Taxes: the normal days of 397 days from 1512 in 14.07 s instead of 14.58 s |
| **Province view icon leak** (`province_view_leak`), 3.0 | profiles | Deletes the hidden modifier icons that an open province view creates on every update and never deletes. Without it the game gets slower the longer you play, most visibly while paused |
| **Knowledge refresh index** (`knowledge_index`), 3.0 | profiles | Answers a country's daily refresh of what it knows of other countries from its lists of cores and claims and a culture-group index, instead of walking every province |
| **Trade power reuse** (`trade_power_skip`), 3.0 | profiles | Keeps a province's daily trade power while nothing it is computed from changed. The values are the game's. Lab: the provinces' daily update 3–6% faster on the base game, Ante Bellum and Anbennar |
| **Country flag search** (`country_flag_scan`), 3.0 | profiles | Tests a country's flags eight at a time once it holds eight or more. The answer is the game's. Matters on late saves of big mods, where countries hold dozens of flags |
| **Parallel loop pool** (`parfor_pool`), 3.0 | profiles | Runs the daily tick's parallel loops on Bellows' own thread pool, in bigger pieces and without an allocation per loop. Same results. Lab: the work outside the AI over 60 days 10% faster on Ante Bellum 1597 and 5% on a base-game save of 1470; a year of Anbennar 13.5% more days a second |
| **Government name shortcut** (`govname_select`), 3.0 | M&T 3.0 | When a country's government name is picked, skips the names whose simple tests fail, testing each test once, instead of every name's triggers in turn. Same answers. Lab, Meiou and Taxes: the 2nd of each month, when the names are picked, about 8% faster |
| **Trigger switch cache** (`trigger_switch_cache`), 3.0 | M&T 3.0 | A `trigger_switch` effect picks its case from triggers read once per session instead of reading every case on every run. The answer could differ only for a case whose reading depends on data that changes during the session. Lab, Meiou and Taxes: about two thirds less time in those effects |
| **Modifier reset in place** (`modifier_reset_in_place`), 3.0 | profiles | Empties a country's modifier list in place instead of freeing and rebuilding it. Same answers |
| **Fleets in reach** (`fleet_reach`), 3.0 | profiles | Builds each province's daily list of fleets in reach from one copy of the fleets. Same lists |
| **Favor update scan** (`favors_scan`), 3.0 | Default | The monthly favor update walks a list of the live countries taken once per month. Same values |
| **Variable effect store** (`variable_op`), 3.0 | M&T 3.0 | The change, subtract, multiply and divide variable effects reuse the entry they found. Same values |
| **Fleet cannon count** (`cannon_merge`), 3.0 | Default | Counts each fleet's cannons for the monthly ranking from the 8 modifiers it reads, not all. Same answers |
| **Army strength sums** (`army_power_memo`), 3.0 | profiles | Computes armies' daily strength in parallel before the country loop and reuses it. Same values |
| **Building modifier sharing** (`building_modifier_share`), 3.0 | M&T 3.0 | Shares one copy of each building's modifier instead of copying it per recalculation. Same values |
| **Main thread core** (`main_affinity`), 3.0 | profiles | Puts the game's main thread on a performance core or the larger-cache die, by the game's own rule |
| **Unit name index** (`unit_name_index`), 3.0 | profiles | Checks a new unit's name against a set of the country's unit names, not every unit. Same names |
| **Single add recalculation** (`modifier_add_calc_once`), 3.0 | profiles | Leaves out a province modifier recalculation that repeats the one just done. Same values |
| **Separatism end** (`separatism_end`), 3.0 | profiles | The day a province's separatism ends is found without searching its owner's history. Same days |
| **Army maintenance** (`land_maintenance`), 3.0 | profiles | Computes a country's army maintenance once per regiment type, not per regiment. Same values |
| **Core expiry** (`core_expiry`), 3.0 | profiles | The monthly check of cores skips a province's history when the core stays anyway. Same cores |
| **Trade node access** (`trade_access`), 3.0 | profiles | A country's list of trade nodes is made with one look at its agreements. Same lists |
| **Unit threat table** (`threat_table`), 3.0 | profiles | The AI's unit threat queries read a copy of the army positions taken once per day. Same answers |
| **Army AI unit scans** (`stage_units`), 3.0 | M&T 3.0 | The AI's army code keeps each unit's strength and skips provinces without armies. Same answers |

### Saving

| Module | Default | What it does |
| --- | --- | --- |
| **Save compression** (`save_compress`) | on | For compressed saves, computes the checksum eight bytes at a time. The file is the game's, byte for byte, except with `save_compress_threads`, which both profiles turn on. Lab: an autosave in 0.831 s instead of 0.873 s |
| **Script variable save** (`variable_write`), 3.0 | profiles | Writes a save's `variables={ ... }` blocks in one write per block. The file is the game's, byte for byte. Matters for Meiou and Taxes, whose saves hold millions of variables |
| **Skip transfer compression** (`transfer_skip`) | on | In single player, "Continue" of a text save no longer compresses the whole file for a multiplayer transfer nobody receives. Hosted multiplayer keeps the copy. Lab: 8.95 s instead of 10.91 s for a 64.5 MB save |
| **Save checksum** (`save_checksum`), 3.0 | profiles | Computes a save's checksum on several threads when saving and loading. Same value |
| **Save decompression** (`save_inflate`), 3.0 | profiles | Unpacks a compressed save faster when it loads. Same contents, checked as the game does |
| **Shorter save stops** (`save_wake`), 3.0 | profiles | Ends each save and load up to 50 ms sooner: wakes the game's sleeping helper thread. Same files |
| **Transfer chunk read** (`transfer_read`), 3.0 | profiles | A joining player reads each chunk of the received save without copying it over and over. Same data |
| **Parallel save writing** (`save_parallel`), 3.0 | profiles | Writes a save's provinces and countries on several threads. Single player only. Same files |

### For testing

| Module | Default | What it does |
| --- | --- | --- |
| **Diagnostics** (`diagnostics`) | off | Lab tools: ten timing profiles and probes, and a check against the game's own code for most modules. Each is a setting of this module, off until chosen. A check makes its module slower |

How each module works and how it checks itself:
[design notes](https://github.com/happy-dwarf-team/bellows/blob/main/docs/design.md).

## Limitations

- **The map redraws less often at speed 5:** about 16 instead of 22 times a second while you do
  nothing (`frame_pacing`). A key press or click still gets a frame at once.
- **Online-service messages can arrive up to 500 ms later** in single player at speed 5
  (`pops_pacing`): Paradox account, friends and chat, telemetry and the news feed. Achievements,
  Workshop mods and multiplayer are not affected.
- **A minimized game at speed 5 runs much faster** in single player (`never_throttle`, in both
  profiles), though not as fast as with the window visible: the year 1720 took 34 s instead of 83,
  and 24 s visible. It uses about 1.15 processor cores instead of 0.5 while it runs, for the same
  work per game day. Paused, in the menu or with the window visible in front nothing changes; a
  window behind another one was not measured.
- **Up to 1 GB of extra memory** during start-up, and at most a quarter of the memory free at
  that moment (`ram_prefetch_budget_mb`).
- **Files must not change while the game starts.** A file written into the game or mod folders
  during start-up may be missed until the next start. See [For mod authors](#for-mod-authors).
- **The first start after a reboot has not been measured** with the plugin, so Bellows makes no
  claim for it.
- **The simulation was timed on few saves:** the base game (1720 and 1821), Anbennar (1445) and,
  for `variable_read`, Meiou and Taxes (1360), on one computer.

## Multiplayer and ironman

Bellows stays on in both. Every module declares that it changes no gameplay, so Anvil keeps it on
in multiplayer and ironman ([what each plugin does](../../docs/multiplayer-ironman/)).

| Date | Bellows | Test | Result |
| --- | --- | --- | --- |
| 15 Nov 2026 | 2.0.0, defaults, on both computers | A new game for 14 months, full out-of-sync check (`-hardoos`), two games on one computer | In sync. The game slowed itself to speed 3 for the player behind |
| 15 Nov 2026 | 2.0.0, on both computers | The host started from a 37 MB text save. `transfer_skip` kept the host's copy; `save_compress_threads` compressed it to 3.1 MB in 0.24 s | The other player received it and started the game |
| 15 Nov 2026 | 2.0.0, host alone | A save written with `save_compress_threads` in a hosted game | It loaded again in a new hosted game |
| 9 Nov 2026 and earlier | 0.17.0, the code of 1.3.0 and a build of 1.4, host only | 233, 231 and 203 game days on one save of 1444, the usual out-of-sync check | Nothing reported |

**Not tested yet:** a client receiving a save written with `save_compress_threads`; ironman and
cloud saves with `save_compress_threads` or `transfer_skip`; a steady speed 5 in multiplayer; mods
in multiplayer.

## Troubleshooting

- **Was Bellows loaded?** `anvil/anvil.log` has one line per start with every module and its
  mode, for example `modules: mimalloc=startup, open_warmup=on, …`. A module shown as `FAILED`
  turned itself off; the line above it says why, and the game went on without it.
  `listing_lookup` shows `off` while `verifypath_listing` is off. When Anvil skips the whole plugin
  (another game build, an unapproved Workshop version), the log and the Anvil panel say so, and the
  game starts without Bellows.
- **Does one module cause the problem?** Untick it under Bellows on the **Plugins** page of Anvil
  Manager, or add it to `disabled_modules` in `anvil/anvil.toml`, for example
  `disabled_modules = ["bellows.range_witness"]`. It applies at the next start.
- **Not faster?** `open_warmup` and `ram_prefetch` pay off from the second start on a mod set.
  Each mod set has its profile in `anvil/data/bellows/profiles/`; deleting that folder makes
  Bellows learn again. The [Benchmark tab](#measure-your-own) gives a fair number.
- **A module counted `mismatches` above 0** in the log or in its `.tsv` file in
  `anvil/data/bellows/`: one of its answers differed from the game's. The module went back to the
  game's code for the rest of the session. Please report it with the log and the `.tsv` file.
- **Reporting a problem:** open a
  [bug report](https://github.com/happy-dwarf-team/bellows/issues/new?template=bug_report.yml) with
  `anvil/anvil.log` of that start, `anvil/data/bellows/settings.toml`, the mods of the playset, and
  whether it happens with Bellows removed. To ask first, post in `#help-and-bugs` on the team's
  [Discord server](https://discord.happydwarf.dev/) with the Bellows tag.

## Updating from an older version

- **From 2.x to 3.0:** update Anvil to 1.29 or newer first. The modules you switched and the
  settings you changed in 2.x stay in effect as your own choices ("changed by you"); everything
  else follows the Automatic profile for your mods. **Reset to defaults...** on Bellows' row drops them.
- **From 1.x to 2.0 or newer:** at the first start Anvil moves your choices to the modules'
  switches and removes those lines from `settings.toml`; `anvil/anvil.log` says which. A module
  you set to `off` stays off, and one that is off by default and that you set to `on` or `verify`
  stays on. Choose these two again: the whole session for the memory allocator (was
  `mimalloc = "on"`) and `save_compress_threads = true` (was `save_compress_parallel = "on"`). A
  profile set to `on` (`tick_profile = "on"` and the like) warns at every start until you set it
  to `true` or remove the line. A 1.x variable such as `ANVIL_BELLOWS_EXISTS_INDEX=off` does
  nothing now; use `disabled_modules`.
- **A module you turned off before 1.4 is on again?** Anvil saves only values that differ from
  the default. If you set `port_table`, `province_modifier_view`, `army_search_memo` or
  `pops_pacing` to `off` while that was their default, no line was kept, and 1.4 turned them on.
  Untick them on the **Plugins** page.
- **From 0.7.0 or earlier:** `anvil/data/bellows/config.toml` and the `EU4SB_<NAME>` variables
  are no longer read; `anvil/anvil.log` notes the old file at each start. Choose your settings
  again in Anvil Manager, then delete the file.
- **From EU4 Startup Boost** (the old name, plugin id `eu4-startup-boost`, up to 0.5.0): Anvil
  does not load the old plugin. Delete `anvil/plugins/eu4-startup-boost/` and
  `anvil/data/eu4-startup-boost/`, then install Bellows. It learns the start-up profiles again at
  the first start of each mod set.

## For mod authors

- **You have nothing to do.** Bellows reads your mod as the game does and gives the game's own
  answers. `setup.log`, `error.log` and `system.log` are the same with and without it (the lab
  compares them in every start-up series), so a script error shows up as it would without Bellows.
- **Files must not change while the game starts.** `verifypath_listing` and `exists_index` answer
  path checks from listings read once during start-up. A file written during start-up may be missed, and a deleted one may still
  be found, until the next start. Edit your files between starts, or turn those modules off while
  you develop.
- **After the main menu is up,** only `verifypath_session` keeps answering: a file added or deleted
  in the game or mod folders counts after at most 30 s. Turn it off if new files must count at
  once. Mods in the game's user folder (Documents) are not affected.
- **Start-up profiles are per mod set** (the enabled mods in `dlc_load.json` and the game build),
  not per mod version. After an update of your mod, the next start adds the new files and drops
  the removed ones, so it may gain a little less.
- **Large scripted effects and triggers** with `$parameter$` and `[[parameter]]` blocks are where
  `metascript_subst` and `metascript_blocks` save the most: about 10 s of Anbennar's start.

## Tested and measured

Every series ran on one lab computer with the original `eu4.exe` 1.37.5 (Steam), in interleaved
runs. The full record, with every run, the statistics and what was not measured:
[Bellows measurements](https://github.com/happy-dwarf-team/bellows/blob/main/docs/measurements.md).

### Start to the main menu

Warm starts (not the first after a reboot) to `Running application` in `system.log`, default
settings and start-up profiles learned on an earlier start. Medians of 5 starts per setup.

| Mod set | Date, Anvil | Setup | Median |
| --- | --- | --- | ---: |
| 10 UI, graphics and music mods | 3 Nov 2026, Anvil 1.8.0 | Anvil without plugins (4 starts) | 40.90 s |
| | | Anvil + `anvil-game` | 40.80 s |
| | | Anvil + `anvil-game` + Bellows 0.19.0 | **12.76 s** |
| Anbennar, Proper 2K UI Enhanced and its Anbennar patch | Oct 2026, Anvil 1.5.2 | Without Anvil | 85.32 s |
| | | Anvil + `anvil-game` + Bellows 0.14.0 | **22.42 s** |
| Base game, no mods | 10 Nov 2026, Anvil 1.18.0 | Anvil + `anvil-game` | 24.58 s |
| | | Anvil + `anvil-game` + Bellows 1.6.0 | **11.69 s** |

The game's logs were the same with and without Bellows, apart from times and counts. On the 10-mod
set the modules compared about 45,700 answers per start with the game's code: 0 differences.

### Bellows 3.0 against 2.2

Days a second at speed 5 with the AI playing every country, four games of each version, December 2026:

| Save | 2.2.0 | 3.0 | Change (90 % interval) |
| --- | ---: | ---: | --- |
| Russia, March 1719, 365 days | 3.63 | **5.13** | +41 % (+28 to +50 %) |
| Base game, January 1795, 181 days | 10.98 | **16.41** | +49 % (+46 to +52 %) |
| Meiou and Taxes 3.0, January 1570, 62 days | 2.01 | **4.65** | +132 % (+127 to +135 %) |

Multiplayer was not tested with 3.0. Not measured: a player country, other computers, and Anbennar and
Ante Bellum with this version.

### A year at speed 5

The base game: the year 1720 (the save of Russia of 17 March 1719, warmed up to 1 January 1720) and
the year from 1 March 1821 (a late autosave, observer mode). The main thread on one processor,
8 workers in both pools, Anvil 1.13.0, 7 November 2026. Medians, with the number of games:

| Setup | Year 1720 | Year from March 1821 |
| --- | ---: | ---: |
| Without Bellows | 27.27 s (6) | 34.05 s (3) |
| Bellows 1.3.0, its own defaults | 19.41 s (6) | 24.94 s (4) |
| Bellows 1.3.0 with the defaults of 1.4 | **16.86 s** (6) | **21.09 s** (4) |

Anbennar: a save of Verne of 11 November 1444, the year 1445 at speed 5, the game on processors
1–7, 6 workers in each pool, Anvil 1.13.0, 7 November 2026, 4 games each:

| Setup | Year 1445 |
| --- | ---: |
| `frame_pacing = "off"` | 55.42 s |
| `frame_pacing` on (default) | **48.42 s** |

### Module by module

Each row compares the module off and on, with the rest of the settings the same. Medians unless
marked.

| Module | What was timed | Off | On | Runs | Date |
| --- | --- | ---: | ---: | --- | --- |
| `range_witness` | Year 1720, only this module on (means) | 27.6 s | **20.6 s** | 3 / 4 | 18 Oct 2026 |
| `frame_pacing` | Year 1720 | 23.4 s | **20.8 s** | 6 / 4 | Oct 2026 |
| `frame_pacing` | A real key press at speed 5, until handled | 56.8 ms | **21.6 ms** | 53 presses each | 28 Oct 2026 |
| `modifier_merge` | Year 1720 | 20.64 s | **19.45 s** | 6 / 5 | 1 Nov 2026 |
| `never_throttle` | Year 1720, window minimized | 82.94 s | **34.37 s** | 5 / 5 | 9 Nov 2026 |
| `never_throttle` | Year 1445 of Anbennar, window minimized | 107.11 s | **65.26 s** | 5 / 5 | 9 Nov 2026 |
| `variable_read` | 2 January 1360, Meiou and Taxes | 12.74 s | **8.29 s** | 3 / 3 | 30 Nov 2026 |
| `is_number` | 1 January 1512 to 3 February 1513, Meiou and Taxes, with the M&T 3.0 profile's other modules | 55.95 s | **54.77 s** | 4 / 4 | 3 Dec 2026 |
| `timed_modifier_skip` | The same span's normal days (tick time), with the M&T 3.0 profile's other modules | 14.58 s | **14.07 s** | 4 / 4 | 3 Dec 2026 |
| `timed_modifier_skip` | The provinces' daily update over 60 days of a base-game save of 1795, with Default's modules | 107.5 ms | **103.4 ms** | 14 / 14 | 5 Dec 2026 |
| `trade_power_skip` | The same, Ante Bellum 1597 | 103.6 ms | **97.19 ms** | 8 / 8 | 5 Dec 2026 |
| `ets_lookup` | The whole tick over 60 days of a base-game save of 1795, with Default's modules | 6.757 s | **6.649 s** | 8 / 8 | 5 Dec 2026 |
| `parfor_pool` | The whole tick over 60 days of Ante Bellum 1597, with Default's modules | 4.553 s | **4.344 s** | 4 / 4 | 5 Dec 2026 |
| `parfor_pool` | The same, a base-game save of 1470 | 3.686 s | **3.523 s** | 6 / 6 | 5 Dec 2026 |
| `parfor_pool` | A year of Anbennar from 1444, days a second | 7.32 | **8.31** | 4 / 4 | 4 Dec 2026 |
| `govname_select` | The 2nd of each month of 397 days from 1512, Meiou and Taxes, with the M&T 3.0 profile's other modules (tick time) | 3.471 s | **3.201 s** | 6 / 6 | 4 Dec 2026 |
| `listing_lookup` | Start of Anbennar | 22.08 s | **18.86 s** | 5 / 5 | 10 Nov 2026 |
| `checksum_defer` | Start of Anbennar | 22.09 s | **20.98 s** | 5 / 5 | 9 Nov 2026 |
| `loc_index` | Start of Europa Expanded: Renewed | 62.40 s | **40.90 s** | 4 / 4 | 26 Nov 2026 |
| `verifypath_session` | "Continue" of the 1821 save (64.5 MB, 10 mods) | 8.55 s | **6.79 s** | 5 / 5 | 4 Nov 2026 |
| `history_add` | The same, after `verifypath_session` | 6.79 s | **6.27 s** | 5 / 5 | 4 Nov 2026 |
| `transfer_skip` | "Continue" of the 1821 save | 10.91 s | **8.95 s** | 5 / 5 | 4 Nov 2026 |
| `transfer_skip` | "Continue" of a base-game save of 1450 (40.2 MB) | 5.84 s | **4.47 s** | 5 / 5 | 4 Nov 2026 |
| `save_compress` | Autosave of the 1719 save, compressed | 0.873 s | **0.831 s** | 6 / 6 | 2 Nov 2026 |
| `save_compress_threads` | The same, on several threads | 0.873 s | **0.612 s** | 6 / 6 | 2 Nov 2026 |
| `save_compress_threads` | Autosave of the 1719 save, compressed, with Default's modules | 0.814 s | **0.634 s** | 4 / 4 | 3 Dec 2026 |
| `save_compress_threads` | Autosave of a Meiou and Taxes 3.0 save of 1512 (79 MB compressed), with `mt3`'s modules | 4.666 s | **2.833 s** | 4 / 4 | 3 Dec 2026 |

On the base game, `listing_lookup` and `checksum_defer` change the start by less than its spread.
With the window visible, `never_throttle` changes nothing. In the lab's checks the modules' answers
matched the game's own in every comparison; the counts are in the record.

### Measure your own

The [Benchmark tab](../../docs/benchmark/) of Anvil Manager starts the game again and again, with
and without Bellows in turn, and shows the median and spread of each. Its times run to the end of
start-up, so they are about 1.5 s longer than those above. You can then send the report, or copy
it into a
[performance report](https://github.com/happy-dwarf-team/bellows/issues/new?template=performance_report.yml).

## The name

Like a smith's bellows, it gets the forge hot sooner.
