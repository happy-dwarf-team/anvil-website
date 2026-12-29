---
title: Writing plugins
description: How Anvil plugins are built, loaded and distributed with plugin API 2.
---

An Anvil plugin is a native Windows DLL (x64) in a folder with a `plugin.toml` manifest.
Anvil loads it into the game process, where it changes game code through the host API and
talks to other plugins through services and events. This page describes plugin API 2;
plugins built for API 1 (Anvil 0.2) are skipped and must be ported.

## Start from the template

The fastest way in is
[anvil-plugin-template](https://github.com/happy-dwarf-team/anvil-plugin-template): a C++
plugin that hooks a function, hooks the middle of another one and has one setting, with CI
and release-please already set up. [Your first plugin](../first-plugin/) walks through it,
and [Recipes](../recipes/) starts from a plugin with no game addresses.
It can also publish each release as a Steam Workshop mod; see
[Publish your plugin on the Steam Workshop](../workshop/).

## The SDK

Every Anvil release has an asset `anvil-sdk-windows-x64.zip` with the headers, the
`anvil.exe` tool and a CMake package:

| Path | What |
| --- | --- |
| `include/anvil/anvil_plugin.h` | the plugin API, a plain C11 ABI |
| `include/anvil/anvil.hpp` | a header-only C++20 wrapper over it |
| `include/anvil/anvil_symbols.hpp` | the types the generated `symbols.gen.hpp` is made of |
| `include/anvil/anvil_game.h` | the service and events of the standard plugin `anvil-game` |
| `include/anvil/anvil_panel.h` | windows of plugins in the overlay, from `anvil-overlay` |
| `include/anvil/anvil_input.h` | keys and mouse buttons for plugins, from `anvil-overlay` (1.18) |
| `include/anvil/anvil_map.h` | map modes of plugins, from the standard plugin `anvil-map` (1.16) |
| `include/anvil/anvil_script.h` | script effects (1.16, with a block from 1.29), the day end (1.18), runs of a mod's scripted effects and the game's own triggers (1.29), from the standard plugin `anvil-script` |
| `include/anvil/anvil_log_throttle.h` | the messages of the game's logs with their counts, from the standard plugin `anvil-log-throttle` (1.20) |
| `include/anvil/anvil_benchmark.h` | the start-up benchmark service (C++: `anvil_benchmark.hpp`) |
| `include/anvil/anvil_modset.h` | the enabled mods and the plugin's settings profile, service `anvil.modset` (1.28) |
| `bin/anvil.exe` | `anvil gen`, `anvil check`, `anvil port` and, from 1.29, `anvil load-test` |
| `tools/symbols-to-digest.py` | turns the `bytes` of a `symbols.toml` into `sha256`, `size` and `any` before a commit (Python 3.11 or newer; 1.28); from 1.29 `anvil check --fill` does it too |
| `cmake/` | the `AnvilPlugin` CMake package with `anvil_add_plugin` |

A plugin repository fetches it in `CMakeLists.txt`, pinned by its hash:

```cmake
cmake_minimum_required(VERSION 3.25)
project(my_plugin LANGUAGES CXX)

include(FetchContent)
FetchContent_Declare(anvil_sdk
    URL https://github.com/happy-dwarf-team/anvil/releases/download/vX.Y.Z/anvil-sdk-windows-x64.zip
    URL_HASH SHA256=<the archive's line in the release's SHA256SUMS.txt>)
FetchContent_MakeAvailable(anvil_sdk)

anvil_add_plugin(my_plugin SOURCES src/plugin.cpp)
```

`anvil_add_plugin` reads `plugin.toml` next to `CMakeLists.txt`, runs `anvil gen` on
`symbols.toml` and `settings.toml`, builds the DLL with the static C runtime, and lays out
`build/plugin/<id>/`. It refuses a manifest whose `api` is not the SDK's. It also adds these
targets:

- `my_plugin-check` runs `anvil check` on the plugin folder; with `-DEU4_EXE=<eu4.exe>` it
  also verifies the symbols against the game and rewrites `symbols.lock`.
- `my_plugin-load-test` (1.29) runs [`anvil load-test`](../manifest/#anvil-load-test) on the built
  folder: Anvil's loader runs the plugin's load without the game, against `eu4.exe` when
  `EU4_EXE` is set.
- `my_plugin-deploy`, with `-DEU4_DIR=<game folder>`, copies the plugin to
  `<game folder>/anvil/plugins/<id>/`.

With an unpacked archive, `find_package(AnvilPlugin REQUIRED)` and
`-DAnvilPlugin_DIR=<sdk>/cmake` do the same. A newer SDK of the same major version keeps
plugins working.

## C, C++ or Rust

- **C:** include `anvil_plugin.h` and the generated `symbols.gen.h`
  ([`examples/hello-c`](https://github.com/happy-dwarf-team/anvil/tree/main/examples/hello-c)).
- **C++:** `anvil.hpp` with the generated `symbols.gen.hpp` and `settings.gen.hpp`. A
  detour whose signature does not match the declared one does not compile
  ([`examples/hello-cpp`](https://github.com/happy-dwarf-team/anvil/tree/main/examples/hello-cpp)).
- **Rust:** a `cdylib` that depends on the safe crate
  [`anvil-sdk`](https://crates.io/crates/anvil-sdk) and says `anvil::plugin!(MyPlugin);`
  ([Rust](../api/#rust) in the host API). `anvil gen --lang rust` writes `symbols.gen.rs`,
  usually from `build.rs`; from Anvil 1.29 include it in one module of the crate, since it
  exports the symbols fingerprint. Link the C runtime statically (`-C target-feature=+crt-static`)
  ([`examples/hello-rust`](https://github.com/happy-dwarf-team/anvil/tree/main/examples/hello-rust),
  [`examples/panel-rust`](https://github.com/happy-dwarf-team/anvil/tree/main/examples/panel-rust)).
  The raw bindings are [`anvil-sys`](https://crates.io/crates/anvil-sys).

## Plugin layout

```
anvil/plugins/<plugin-id>/
  plugin.toml      manifest
  symbols.toml     the game addresses the plugin uses (optional)
  settings.toml    what the player can change (optional)
  <entry>.dll      plugin binary
  ...              any read-only files the plugin needs
```

Treat the plugin folder as read-only. Write caches, learned data and settings to
`anvil/data/<plugin-id>/`; `data_dir` gives you that path. The
[manifest reference](../manifest/) covers all three TOML files.

## Entry point

Export one function:

```c
#include <anvil/anvil_plugin.h>

ANVIL_PLUGIN_EXPORT AnvilResult anvil_plugin_load(const AnvilHost *host, AnvilPlugin *self) {
    host->log(self, ANVIL_LOG_INFO, "hello from my plugin");
    return ANVIL_OK;
}
```

In C++, derive from `anvil::Plugin`, override `load(anvil::Host&)` and write
`ANVIL_PLUGIN(MyPlugin)`. Changes requested in the load are enabled together when it
returns `ANVIL_OK`. Return an error, throw from `load()`, or crash, and Anvil rolls back
every change of the plugin while the game keeps starting.

## Phases

| Phase | When it runs | Use it for |
| --- | --- | --- |
| `early` | On the game's main thread at the executable entry point, before the game's C runtime starts. Loading DLLs and starting threads is allowed; there is no UI yet. | Changes that must be in place before the game runs its first line, such as allocator or file I/O changes. |
| `main` | On an Anvil thread right after the early phase, while the game starts up. | Everything else. |

## Game addresses

Every address a plugin uses in `eu4.exe` is declared once in `symbols.toml`, with the bytes
expected there. Before the plugin DLL is loaded, Anvil compares every symbol with the
running game; on a mismatch, or on another game build, it skips the plugin and logs the
symbol and the first differing byte. Host calls take these symbols, never raw addresses
inside `eu4.exe`. A plugin without `symbols.toml` uses no game addresses and loads on every
build.

From Anvil 1.29 a DLL built with its SDK is also bound to the `symbols.toml` it was built from:
the generated headers export a fingerprint of the list, and Anvil refuses a DLL built from
another one, so build again after every change of the file
([The DLL and its symbols.toml](../manifest/#the-dll-and-its-symbolstoml)).

`anvil check` runs the same verification offline, and CI checks a committed
`symbols.lock` without the game. See [symbols.toml](../manifest/#symbolstoml) and
[anvil check](../manifest/#anvil-check).

## Ironman and multiplayer

`affects_gameplay = true` marks a plugin that can change the simulation. Such a plugin
depends on the standard plugin `anvil-game`, which reports game sessions. In an ironman or
multiplayer session Anvil suspends all of its changes and puts them back afterwards,
unless the manifest offers an opt-in and the player allows it in `anvil/anvil.toml`. The
plugin hears `anvil.suspended` and `anvil.resumed`, and from Anvil 1.29 no other event while it
is suspended; see the [Host API](../api/#events).

## Crashes and safe mode

When the game crashes, Anvil writes a report to `anvil/crashes/` (`.json`, `.txt` and a
small minidump; the last 10 are kept). From Anvil 1.29 the minidump comes from a helper
process, `anvil-crash.exe` in `anvil/versions/<version>/`, which reads the game from outside, so a crash that holds the
game's heap still gets one. The report attributes the crash at one of four levels: in a
plugin's code, in a plugin's change, a plugin on the stack, or no plugin involved. It never
says a plugin caused it. From 1.29 a plugin that only a scan of the stack found, which may be
left over from an earlier call, is listed as possibly on the stack and does not raise the level.
The report lists the plugins with their `issues` links, so set `issues` in your manifest.
Nothing is uploaded.

After two failed starts in a row, the next start is a safe one, and the log says why. From
Anvil 1.29 a start journal (`anvil/data/anvil/start-journal.txt`) decides it. A failed start
crashed before a game was running, also while a save loaded, or ended before the main menu
without closing itself: a hang the player ended, a game killed from outside. A start that
Windows ended as it shut down, restarted or signed out does not count (not tried with a real
shutdown yet). When the crashes were in
a plugin's code or change, the safe start leaves out only those plugins; otherwise it is safe
mode, which loads only `anvil-game` and `anvil-overlay`. The start after that loads every plugin
again. [`anvil check --game`](../manifest/#anvil-check) says what the next start will do.

## Next

- [Your first plugin](../first-plugin/), from the template
- [Manifest reference](../manifest/): `plugin.toml`, `symbols.toml`, `settings.toml`
- [Host API](../api/): changes, chains, services and events
- [Publish your plugin on the Steam Workshop](../workshop/)
- [List your plugin](../catalog/) on the Plugins page
