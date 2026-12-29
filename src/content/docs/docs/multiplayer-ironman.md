---
title: Multiplayer, ironman and achievements
description: What each plugin does in multiplayer and ironman, what happens to the game's checksum, and what has and has not been tested.
---

Anvil and its plugins live outside the files the game's checksum covers. What a plugin does
in multiplayer and ironman depends on the plugin. Each one declares whether it changes
gameplay, and Anvil acts on that.

## Plugin by plugin

| Plugin | Declares gameplay changes | Multiplayer | Ironman |
| --- | --- | --- | --- |
| [Bellows](../../plugins/bellows/) | No | Stays on, tested on both computers | Stays on |
| [Mei](../../plugins/mei/) | No; its module **Family names first for new people** does | Stays on, not tested; the module off, unless you allow it | Stays on; the module off, unless you allow it |
| [Hamweard](../../plugins/hamweard/) | No | Stays on, restarts as usual | Stays on |
| [Tongs](../../plugins/tongs/) | Yes | Off, unless you allow it | Off, unless you allow it |
| Standard plugins (`anvil-game`, `anvil-overlay`, `anvil-log-throttle`, `anvil-map`, `anvil-script`, `anvil-inspector`, `anvil-script-profiler`, `anvil-update` from 1.29) | No | Stay on | Stay on |

- **Bellows in multiplayer:** the host ran Bellows, the other computer did not: 233 game days on
  0.17.0 and 231 on the code of 1.3.0, on one save. The second run was at speed 3, because the
  other computer could not keep up at 5. Both runs used the defaults of their code, so the four
  simulation modules that Bellows 1.4 turns on by default were off. On 9 November 2026 a build of
  1.4 with those modules on ran 203 days at speed 3 the same way. In all three runs the game's
  usual out-of-sync check, which compares the random-number count and seed, reported nothing.
  On 15 November 2026 Bellows 2.0.0 with its defaults ran on both computers, in a new game for 14
  months with the full out-of-sync check (`-hardoos`), and the game reported nothing. Both games
  ran on one computer, so the game slowed itself to speed 3 for the player who lagged behind.
- **Mei in multiplayer:** every player needs the same mods anyway, and a player without Mei
  sees names written with it wrongly.
- **Hamweard in multiplayer:** Exit to Menu restarts the game as usual, by the plugin's own check.
  Tested on Steam on 6 November 2026 with Hamweard on both computers: in about four months of game
  the game's usual out-of-sync check reported nothing, a client rejoining the running campaign
  included.
- **`has_dlc` for plugins in multiplayer:** from Anvil 1.20 a mod can ask
  `has_dlc = "anvil:<id>"` whether a plugin is on. In multiplayer it is false on every computer,
  as without Anvil, so every computer takes the same branch. Tested in single player only.

Apart from the game with Bellows 2.0.0 on both computers, none of these tests used `-hardoos`,
which compares all 140 checksums of the game state, so they do not show that the state stayed
identical ([FAQ](../faq/)).

Each plugin's page has the details and the source of each test.

## How Anvil handles a plugin that changes gameplay

Anvil loads it, then takes its changes out of the game while an ironman or multiplayer session
runs, and puts them back afterwards. The log says
`[<plugin-id>] suspended: affects gameplay and …`. A host alone in a multiplayer game does not
count yet: the game's own check asks for other players, so suspension starts when the first one
joins. From Anvil 1.29 a suspended plugin also hears no events, such as each frame or each day of
the game, until it is resumed; before, only its changes were out. If the plugin offers it, you can
allow it there: tick it on the Manager's **Plugins** page, or edit `anvil/anvil.toml`:

```toml
allow_ironman = ["tongs"]
allow_multiplayer = []
```

A session that is both ironman and multiplayer needs both.

### Plugins with modules

From Anvil 1.22 a plugin can be split into modules, each with its own switch and its own
gameplay flag. Anvil then suspends only the modules that change the game, and the rest of the
plugin keeps working in ironman and multiplayer. A module is named `<plugin>.<module>`: switch
it and allow it in ironman or multiplayer on the Manager's **Plugins** page, under its plugin, or
in `anvil/anvil.toml`:

```toml
allow_ironman = ["smithy.drill_all"]
disabled_modules = ["smithy.sharp_text"]
```

In multiplayer the hash covers each module that changes the game and acts, like a plugin.

From Anvil 1.23 the hash also covers the values of the settings that change the game, so
players with the same plugins and different values see different codes. During a
multiplayer game those settings are locked: the overlay cannot change them until the game
ends. Ironman alone locks nothing, and settings such as keys or logging stay free. Outside
a game the overlay shows the code a multiplayer game started now would have, so players can
compare it in the lobby, and again after the start.

From Anvil 1.29 the code also covers Anvil's version and the files of each plugin that changes the
game as they loaded, so two copies of one version with different files give different codes. A
plugin that says it does not change the game is not in the code, and a plugin is native code that
can do more than it says; the notice says both. Tried in single player only, with the code of a
multiplayer game started now.

## Notices in the game

During a session, a notice in the top right corner says what Anvil does there:

- **Multiplayer** shows in every multiplayer game. It shows a short hash of the plugins that
  change the game and act, which every player should see the same, with how many act, or says
  that none acts. From Anvil 1.29 it reads "Multiplayer code: XXXX-XXXX-XXXX-XXXX. Every player
  should see the same." and says what the code covers. From Anvil 1.14 its **x** closes it until
  that session ends; the next session shows it again.
- **Ironman with gameplay plugins** shows while a plugin you allowed in ironman acts. It says
  that achievements stay enabled but such plugins may break Paradox's rules for them, and it
  cannot be closed. From Anvil 1.22 it also names the plugins and modules that act because you allowed them.

## Checksum and achievements

A mod that holds only `descriptor.mod` and an `anvil/` folder does not change the game's
checksum. A mod that adds files the checksum covers changes it, with or without Anvil. The
team's plugin mods are published with a check that refuses such a change.

In one test (EU4 1.37.5 from Steam, Anvil 0.2 with a plugin in the game folder, and a mod that
holds only an `anvil/` folder), the checksum in the main menu stayed the vanilla one, and a new
ironman game did not name a modified game. On 4 November 2026, with Anvil 1.9 and Hamweard
in ironman, two new ironman games in a row showed that achievements can be earned.

## What has not been tested

- No achievement has been earned in a full ironman campaign with Anvil yet, or on GOG. One was
  earned on Steam on 6 November 2026, 6.5 months into a campaign started after a Hamweard return,
  with Tongs allowed in ironman.
- Anvil's suspension has been seen in a live ironman game (Hamweard 1.1.0, 4 November 2026), not
  yet in a live multiplayer session.
- Multiplayer has been tested with Bellows on the host (one vanilla save, the defaults of 1.4 at
  speed 3 only), with Hamweard on both computers, and on 15 November 2026 with Bellows 2.0.0 and
  Hamweard 1.5.0 on both computers in a new game with `-hardoos` (14 months, speed 3 to 5). That
  test also showed the settings lock of Anvil 1.23 with a second player.
- A campaign continued from a loaded save has not been seen to stay in sync yet. In our test (two
  games on one computer, a GOG host and a Steam client) the host left the multiplayer session
  after the start, also with Bellows' save modules off; whether the game does this without any
  plugin is not checked yet.

If you play these and something goes wrong, or goes right where we say "not tested",
[tell us](https://github.com/happy-dwarf-team/anvil/issues/new/choose).
