---
title: Your first plugin
description: Build, check, test and release an Anvil plugin from the template.
---

This guide takes
[anvil-plugin-template](https://github.com/happy-dwarf-team/anvil-plugin-template) from a new
repository to a release. The template is a C++ plugin for plugin API 2. It hooks a function
(the game-speed object), hooks the middle of another one (the return to the main menu) and
has one setting.

A plugin that needs no game addresses is simpler still: start from [Recipes](../recipes/)
instead.

## What you need

- Windows x64.
- Visual Studio 2022 or its Build Tools, with **Desktop development with C++** and its
  **C++ CMake tools for Windows** (CMake 3.25 or newer).
- Git.
- EU4 1.37.5 with [Anvil 1.10 or newer installed](../../install/). 1.10 is the first Anvil
  that checks game addresses by their `sha256` and `size`.

Run the commands in **Developer PowerShell for VS 2022**. Visual Studio's CMake is on the
`PATH` there, not in a plain PowerShell.

## 1. Create the repository

On GitHub, open the template and choose **Use this template → Create a new repository**,
then clone it. The template's
[file list](https://github.com/happy-dwarf-team/anvil-plugin-template/blob/main/docs/plugin.md)
says what each file is for.

## 2. Name the plugin

Rename everything that is still the template's.
[Make it yours](https://github.com/happy-dwarf-team/anvil-plugin-template#make-it-yours) in the
template's README lists each file and what to change. CI warns about each one you miss,
without failing the build.

Two names matter for the steps below:

- **The plugin id**, `id` in `plugin.toml`: lowercase letters, digits and `-`, such as
  `my-plugin`. The plugin folder has this name.
- **The CMake project**, `project(my_plugin …)` in `CMakeLists.txt`. The targets
  `my_plugin-check` and `my_plugin-deploy` take this name.

## 3. Declare the symbols

Every game address the plugin touches is a `[symbol.<name>]` in `symbols.toml`. The
template declares the Steam and GOG builds, so a symbol says where it is in each:

```toml
builds = ["eu4-1.37.5-steam-win64", "eu4-1.37.5.2-gog-win64"]

[symbol.speed_object]
memory = "code"
signature = "void* (void* session)"

[symbol.speed_object.build."eu4-1.37.5-steam-win64"]
rva = 0x8024D0
sha256 = "AE4C23FB37CE181F11EF2E3EAF4BAC498572CD06FA1783BB0BBCFE0FE93A1407"
size = 8      # returns the game-speed object, a field at session+0x418

[symbol.speed_object.build."eu4-1.37.5.2-gog-win64"]
rva = 0x801850
sha256 = "8F07B1074C83410F33EBF37059EF5D88E560BD1B81DECD74D35506EC5408E384"
size = 8      # the same getter; the field is 0x10 lower on GOG, at session+0x408
```

`sha256` is the SHA-256 of the `size` bytes at `rva`. Anvil reads those bytes from the
running game and compares the digest. So the file states which code it expects without
holding a copy of it.

At build time `anvil gen` turns the file into `symbols.gen.hpp`. The code then says
`sym::speed_object`, and a detour that does not match the signature does not compile. The
[manifest reference](../manifest/#symbolstoml) lists every key.

### Steam and GOG

The template lists two builds, so every symbol needs its place in both. The template's two
symbols show the two cases:

| Case | Example | What you write |
| --- | --- | --- |
| The same bytes at another address | `idle_exit` | `sha256` and `size` once, and an `rva` per build: `build."<id>" = { rva = … }` |
| Other bytes | `speed_object`, which reads a field that is 0x10 lower on GOG | `rva`, `sha256` and `size` in a `[symbol.<name>.build."<id>"]` table per build |

- **Finding a function on GOG:** most functions kept their bytes apart from addresses and
  some offsets, so a disassembler finds them by their code. Keep the bytes you compare on
  your own machine, and run the check of [step 5](#5-check-it-against-the-game) with each
  build's `eu4.exe`.
- **One build only:** write `build = "<id>"` instead of `builds`, and give `rva`, `sha256`
  and `size` in the symbol itself. On the other build Anvil skips the plugin, and the game
  starts without it.

[Several builds](../manifest/#several-builds) has every rule.

### Your own symbols

The template's symbols are examples. Find your own function in `eu4.exe` with a disassembler
such as Ghidra. While you work, write the bytes you expect as `bytes` (`??` for a byte that
may differ):

```toml
[symbol.my_function]
rva = 0x123450
bytes = "40 53 ?? ?? 90 90"      # an invented example, not the game's code
memory = "code"
```

Before you commit, run Anvil's
[`tools/symbols-to-digest.py`](https://github.com/happy-dwarf-team/anvil/blob/main/tools/symbols-to-digest.py)
on `symbols.toml`. From Anvil 1.28 it is also in the SDK archive's `tools/`. It replaces
each `bytes` with `sha256`, `size` and `any`, so your repository carries no code of the
game.

With the SDK of Anvil 1.29 or newer, its `bin/anvil.exe` does this itself:
`anvil check <plugin folder> --fill --exe <eu4.exe>`, once per build, rewrites `symbols.toml`
in place and checks it. A new symbol then needs only its `rva` and `size`: `--fill` takes the
`sha256` from your `eu4.exe` ([anvil check](../manifest/#anvil-check)).

- **To see the bytes again later,** run `anvil check --exe <eu4.exe> --dump-bytes <file>`
  (Anvil 1.28). It writes them to a file outside the plugin folder, for you alone
  ([anvil check](../manifest/#anvil-check)).
- **Describe the code** in `note` by its address and what it does, not by names a debugger
  shows.

`anvil check` then verifies what you wrote.

## 4. Build

Point `EU4_EXE` at the game's `eu4.exe` and `EU4_DIR` at its folder:

```powershell
cmake -S . -B build -G "Visual Studio 17 2022" -A x64 -DEU4_EXE="C:/Program Files (x86)/Steam/steamapps/common/Europa Universalis IV/eu4.exe" -DEU4_DIR="C:/Program Files (x86)/Steam/steamapps/common/Europa Universalis IV"
cmake --build build --config Release
```

The first configure downloads the SDK archive pinned in `CMakeLists.txt`. The plugin lands
in `build/plugin/my-plugin/`.

With the SDK of Anvil 1.29 or newer, the DLL carries a fingerprint of `symbols.toml`, and an
Anvil of 1.29 or newer refuses it next to another `symbols.toml`. Build again after every change of that file
([The DLL and its symbols.toml](../manifest/#the-dll-and-its-symbolstoml)).

## 5. Check it against the game

```powershell
cmake --build build --config Release --target my_plugin-check
```

This runs `anvil check --exe`. It verifies every symbol against `eu4.exe` (build, digest,
memory kind, instruction boundaries) and rewrites `symbols.lock`, which keeps one check per
build. Run it again with the other build's `eu4.exe`, or drop that build from `builds`:

```powershell
cmake -S . -B build -DEU4_EXE="C:/GOG Games/Europa Universalis IV/eu4.exe"
cmake --build build --config Release --target my_plugin-check
```

Commit `symbols.lock` with `symbols.toml`. CI has no game. It fails when the lock does not
match `symbols.toml`, misses a declared build or records problems.

With the SDK of Anvil 1.29 or newer you can also load the plugin as the game would, without
starting it:

```powershell
cmake --build build --config Release --target my_plugin-load-test
```

This runs [`anvil load-test`](../manifest/#anvil-load-test) on the built folder. Anvil's loader
verifies `symbols.toml` against `eu4.exe` and runs the plugin's load with the real host table,
then lists what loaded, the changes the plugin holds and the lines it logged. The game itself
never runs, so no game event comes. Without `EU4_EXE` it loads against a stand-in image laid out
from `symbols.toml`, which also works in CI.

## 6. Deploy and run

Close the game, then:

```powershell
cmake --build build --config Release --target my_plugin-deploy
```

This copies the plugin to `<game folder>/anvil/plugins/my-plugin/`. Start EU4 as usual and
open `anvil/anvil.log`. It lists the plugin with its status and its changes, then the
plugin's own lines: `loaded on Anvil …`, the first game-speed object, and one line each time
you return to the main menu.

If a symbol does not verify, the log names the symbol and the byte. Anvil skips the plugin,
and the game runs on. See [Troubleshooting](../../troubleshooting/).

Now replace `src/plugin.cpp` with your own code:

- [Recipes](../recipes/) has a start without game addresses.
- The [Host API](../api/) lists what the host offers, such as
  [the game's events and date](../api/#anvil-game).
- [`settings.toml`](../manifest/#settingstoml) and [Translations](../manifest/#translations)
  describe the player's settings and their texts. The template's
  [file list](https://github.com/happy-dwarf-team/anvil-plugin-template/blob/main/docs/plugin.md)
  says how to remove its setting and what its CI requires of the translations.

## 7. Release

The template's CI builds with warnings as errors, runs `anvil check . --format github` and
packages the plugin. Releases use [release-please](https://github.com/googleapis/release-please):

1. Turn on the repository settings in the template's
   [CI and releases](https://github.com/happy-dwarf-team/anvil-plugin-template/blob/main/docs/releases.md).
   Without them release-please cannot open its pull request.
2. Merge a commit of a type that releases, such as `feat:` or `fix:`. release-please opens
   the release pull request.
3. Merge the release pull request. It tags `vX.Y.Z` and creates a **draft** release with a
   zip of the plugin folder, a Workshop mod zip and `SHA256SUMS.txt`. In a public repository
   the zips also get build attestations.
4. Publish the draft on GitHub to make the release public. With a `RELEASE_PLEASE_TOKEN`
   secret, the release workflow publishes it itself.

The release has the zip the [Plugins page](../catalog/) reads. To publish the mod on the
Steam Workshop from CI, see [Publish your plugin on the Steam Workshop](../workshop/).

## Next

- [Publish your plugin on the Steam Workshop](../workshop/)
- [List your plugin](../catalog/) on the Plugins page
- [Manifest reference](../manifest/) and [Host API](../api/)
