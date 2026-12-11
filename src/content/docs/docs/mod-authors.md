---
title: For mod authors
description: What your mod can do with Anvil from text files alone, the tools Anvil gives modders in the game, and when you need a plugin.
---

You write EU4 mods in the game's own files, and you do not want a compiler. This page gathers what
Anvil gives you there: features a mod uses from text files, tools that show what your scripts do
while you play, and the point where a feature needs a plugin. Everything here works with the mod
set your players already have; without Anvil the game ignores it.

## From text files, with no plugin

| What | From | What your mod writes |
| --- | --- | --- |
| [A map mode](../plugins/map-mode-files/) | Anvil 1.26 | a text file in `<mod>/anvil/map_modes/`: a button on the minimap, rules that colour provinces by a flag, a variable, a modifier or the owner, a tooltip line and a legend |
| [Ask whether a plugin is on](../plugins/api/#script-effects-and-the-day-end) | Anvil 1.20 | `has_dlc = "anvil:<plugin id>"` in any trigger: true in a single-player campaign when that plugin runs, false in multiplayer and without Anvil |

Neither needs approval from the player: a map-mode folder is not a plugin, and `has_dlc` only reads.
Neither changes the game's checksum.

`has_dlc` lets one mod work with and without a plugin. For example, an event option that calls a
plugin's effect only when the plugin is there:

```
option = {
    name = my_event.1.a
    if = {
        limit = { has_dlc = "anvil:my-plugin" }
        my_plugin_set_terrain = forest
    }
}
```

## Tools for modders in the game

Anvil installs the first four with itself. Their windows are off until you turn them on in the
Anvil panel's **Plugins** tab (Ctrl+Shift+F12 in the game) or in Anvil Manager; the shorter
`error.log` is on by default.

- **[A shorter `error.log`](../using-anvil/#a-shorter-errorlog)** and **[the script errors
  panel](../using-anvil/#the-script-errors-panel)**: the game's script errors grouped by kind as
  they happen, with **Open in VS Code** for a file and line, and the event or option that was
  running when the game says it.
- **[The inspector](../using-anvil/#the-inspector)**: the flags, variables and timed modifiers of
  the province on screen, its owner and your country, and their ruler, heir and consort.
- **[The script profiler](../using-anvil/#the-script-profiler)**: which events, decisions,
  on_actions and scripted triggers cost the game its time, written to a CSV too.
- **[Model reload](https://github.com/happy-dwarf-team/anvil/blob/main/docs/model-reload.md)**
  (Anvil 1.25): reloads the meshes, textures, animations and entities you saved, in the running
  game.
- **[Etch](https://etch.happydwarf.dev/)**: a preview of interface (`.gui`) files in Visual Studio
  Code, and a comparison with the window open in the running game.

## When you need a plugin

A plugin is native code: a DLL in C, C++ or Rust that the player approves before it runs. You need one to
add an effect of your own to the game's script language, to act once a game day after the game's
own day, to read the world beyond what triggers ask, or to draw a window of your own. A plugin can
ship inside your mod, in its `anvil/` folder ([plugins from mods](../plugins-from-mods/)), and a
mod and its plugin can be built together: the example
[`hello-script`](https://github.com/happy-dwarf-team/anvil/tree/main/examples/hello-script) is a
plugin with its mod.

Start with [the overview](../plugins/overview/) and [your first plugin](../plugins/first-plugin/).
