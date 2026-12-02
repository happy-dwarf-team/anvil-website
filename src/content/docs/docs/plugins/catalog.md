---
title: List your plugin
description: Add a plugin to the Plugins page of this website.
---

The [Plugins page](../../../plugins/) lists plugins that have a public release. To add yours,
open a pull request on [anvil-website](https://github.com/happy-dwarf-team/anvil-website) with
one Markdown file. The maintainer reviews it and decides on merging.

The **Catalog** page of Anvil Manager is a separate list. It holds the team's plugins only.

## What the page shows by itself

At build time the site reads your latest GitHub release and the `plugin.toml` of that
release. The page then shows the version and date, the Anvil version the plugin requires
(`anvil`), whether it changes gameplay (`affects_gameplay`), the game build (`build` from
the `symbols.toml` that `symbols` names, or every build without one), and a download button
with size and SHA-256. You do not repeat these in the Markdown.

### What your release needs

A release shaped like those of Bellows and Tongs:

- an asset with a fixed name, `<plugin-id>-windows-x64.zip`, that contains the folder
  `<plugin-id>/` with `plugin.toml`, the DLL and the other files of the plugin;
- `SHA256SUMS.txt` next to it, with the archive's SHA-256 in `sha256sum` format;
- `plugin.toml` in the repository at the release tag, by default at `plugin/plugin.toml`,
  and the `symbols.toml` it names, if any.

Other names can be set in the frontmatter. A repository made from the
[template](../first-plugin/#7-release) keeps `plugin.toml` at the root, so it sets
`manifestPath: plugin.toml`. The template's Package step writes the fixed name next to
`<id>-<version>.zip`. A repository made from the template before that adds a copy under the
fixed name to that step in `.github/workflows/build.yml`: the release workflow uploads every
zip in `dist/` and adds it to `SHA256SUMS.txt`.

## The file

Add `src/content/plugins/<plugin-id>.md`. The file name is the page URL
(`/plugins/<plugin-id>/`) and must match the plugin id.

```markdown
---
name: My Plugin
summary: One or two sentences for the plugin card.
tagline: One sentence that says what the plugin does for the player.
repo: https://github.com/you/my-plugin
status: released
gameBuilds: ['eu4-1.37.5-steam-win64']
affectsGameplay: false
---

What the plugin does for the player, in one or two sentences.

## What you get
## Install
## Settings
## Limitations
```

| Field | Required | Meaning |
| --- | --- | --- |
| `name` | yes | Display name. |
| `summary` | yes | Card text and page description. |
| `tagline` | yes | One sentence in a player's words, without jargon; shown where the plugin is listed outside this site. |
| `repo` | yes | GitHub repository URL. |
| `status` | yes | `planned`, `in-development` or `released`. |
| `gameBuilds` | yes | The `build` from the plugin's `symbols.toml`, or `['*']` if the plugin has none and runs on every build; used when GitHub cannot be reached. |
| `affectsGameplay` | yes | `affects_gameplay` from `plugin.toml`; used when GitHub cannot be reached. |
| `order` | no | Position on the Plugins page, lower first; default 100. |
| `highlight` | no | One measured result for the card: `label`, `before`, `after`. |
| `asset` | no | Release asset name, if not `<plugin-id>-windows-x64.zip`. |
| `manifestPath` | no | Path of `plugin.toml` in the repository, if not `plugin/plugin.toml`. |
| `workshop` | no | Steam Workshop item id of the plugin's mod, in quotes (`'3823747170'`). The page and the card then link the Workshop item; see [Publish your plugin on the Steam Workshop](../workshop/). |

The list is also published as data at [`plugins.json`](../../../plugins.json), with each
plugin's id, name, tagline, repository, status, order, page URL, icon and Steam Workshop URL
(`workshop`, or `null`).
[happydwarf.dev](https://happydwarf.dev/) reads it to list the team's plugins.

An icon is optional: `src/assets/plugins/<plugin-id>.svg`, following the icon rules in
[DESIGN.md](https://github.com/happy-dwarf-team/anvil-website/blob/main/DESIGN.md#plugin-icons).
The same icon is the base of the plugin's
[Steam Workshop thumbnail](../workshop/#the-workshop-page).

## Content rules

- Write in English and start with what the plugin does for the player.
- Keep the four sections above, in that order, on every plugin page. **What you get** is in a
  player's words. **Install** names the Anvil version, links to
  [Install plugins](../../install-plugins/) and adds only what is special about this plugin.
  **Settings** says what is worth changing. **Limitations** holds everything you do not promise.
- Put technical details and measurements below them.
- Set `affectsGameplay` honestly. Players read it as a multiplayer and Ironman warning.
- Add the plugin to the table on [Multiplayer, ironman and achievements](../../multiplayer-ironman/).
- Give every measurement its source and conditions: game build, mods, number of runs,
  plugin version. Mark what has not been verified.
- Do not imply affiliation with Paradox Interactive.
