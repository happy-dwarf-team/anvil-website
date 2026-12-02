---
title: Publish your plugin on the Steam Workshop
description: Distribute an Anvil plugin as a Steam Workshop mod and publish every release from CI with paradox-workshop-publish.
---

A plugin can reach Steam players as a Steam Workshop mod. Players subscribe to it, enable it
in the Paradox launcher and approve the plugin in Anvil; see
[Plugins from mods](../../plugins-from-mods/) for what they see. The Workshop serves Steam
players only: GOG players install the release zip.

You create the Workshop item once, from your computer. After that, CI publishes every
release with [paradox-workshop-publish](https://github.com/happy-dwarf-team/paradox-workshop-publish)
(`pdx-ws`), a command-line tool and GitHub Action.

## What is in the mod?

`descriptor.mod` and, next to it, `anvil/<plugin-id>/` for each plugin the mod carries: the
plugin folder as `anvil_add_plugin` lays it out. Every change to any file in that folder is
a new version that players have to approve.

In Anvil's lab tests on EU4 1.37.5
([design notes, §14](https://github.com/happy-dwarf-team/anvil/blob/main/docs/design.md#14-workshop-distribution-and-trust)),
such a mod kept the game's checksum and ironman achievements, and a private Workshop upload
delivered the DLL byte for byte.

## What the template already has

A repository made from
[anvil-plugin-template](https://github.com/happy-dwarf-team/anvil-plugin-template) is ready
for the Workshop:

- **The mod** in `workshop/`: `descriptor.mod`, `description.md` and `thumbnail.png`. The
  built plugin in `workshop/anvil/<plugin-id>/` is not in Git: CI puts it there.
- **The `pdx-ws` configuration** in `workshop.toml`. With `checksum = "keep"`, `pdx-ws`
  refuses a mod that would change the game's checksum. With `client_content = false`, only
  CI uploads the plugin.
- **A dry run** on every pull request: the job summary shows what a release would publish.
- **The workflow `workshop-publish.yml`**, which publishes the mod when you publish a
  release. It is off until the variable `WORKSHOP_PUBLISH` is `true`.

What each workflow does: the template's
[CI, releases and the Workshop workflow](https://github.com/happy-dwarf-team/anvil-plugin-template/blob/main/docs/releases.md).

## Set it up once

You need Steam running and logged in to the account that owns EU4 and will own the item, and
the [GitHub CLI](https://cli.github.com/) (`gh`).

1. **Install `pdx-ws` 1.1.0 or newer** from its
   [releases](https://github.com/happy-dwarf-team/paradox-workshop-publish/releases), as the
   [setup guide](https://github.com/happy-dwarf-team/paradox-workshop-publish/blob/main/docs/guide/setup.md)
   describes. Keep the files of the archive together and put the folder on your `PATH`.
2. **Create the Workshop item** with placeholder content. `pdx-ws init` refuses a mod that
   holds `anvil/`, so remove a build you copied there and check the plan first:

   ```powershell
   Remove-Item workshop/anvil -Recurse -Force -ErrorAction Ignore
   pdx-ws plan
   pdx-ws init
   ```

   `pdx-ws init` works through the Steam client (client mode). It creates a **private** item
   with the descriptor's name and tags and the preview, uploads the placeholder, and writes
   the item's `remote_file_id` into `workshop/descriptor.mod`. Commit that line through a
   pull request: every later publish finds the item by it. The plugin arrives with the first
   release CI publishes.
3. **Create the `steam-workshop` environment** in the repository:

   ```powershell
   gh api --method PUT repos/OWNER/REPO/environments/steam-workshop
   ```

   Then, in **Settings → Environments → steam-workshop**, add yourself as a required reviewer
   and allow only the tags `v*`.
4. **Save a Steam session** in the environment. Read the [security notes](#security) first.
   `session export` asks for your password and Steam Guard code once:

   ```powershell
   pdx-ws session export --user my_steam_name | gh secret set STEAM_SESSION --env steam-workshop
   gh secret set STEAM_USERNAME --env steam-workshop --body my_steam_name
   ```

   Several plugins in one GitHub organization can share one session, as organization
   secrets limited to those repositories. The environment then keeps no secrets of its own
   but still gates every publish. Every workflow in those repositories can read an
   organization secret; the
   [setup guide](https://github.com/happy-dwarf-team/paradox-workshop-publish/blob/main/docs/guide/setup.md#several-repositories-in-one-organization)
   explains when that is acceptable.
5. **Turn publishing on:**

   ```powershell
   gh variable set WORKSHOP_PUBLISH --body true
   ```

## Publish a release

1. Merge the release pull request. `release.yml` tags `vX.Y.Z` and creates a draft release;
   wait until it has attached the zips.
2. Edit the release notes if you like and **publish the draft**. The notes become the
   Workshop change note. With a `RELEASE_PLEASE_TOKEN` secret, `release.yml` publishes the
   release itself.
3. Approve the `steam-workshop` deployment of the `workshop-publish` run.

The workflow downloads the release's plugin zip and checks its build attestation (in a
private repository, only its line in `SHA256SUMS.txt`), so the Workshop gets exactly the
build GitHub serves. It publishes the mod in steamcmd mode with the saved session.

- **Visibility:** publishing never changes it. Make the item public on Steam when you are
  ready.
- **Description:** every publish replaces the Workshop description with
  `workshop/description.md`. Remove `description` from `workshop.toml` to keep the text you
  write on Steam.
- **Expired session:** the job fails with exit code 3. Run `pdx-ws session export` again to
  replace the secret.
- **Players:** every published version is a new version. Anvil asks them to approve it, and
  the version they approved keeps running until they do.

## The Workshop page

- **The title** is `name` in `workshop/descriptor.mod`, the same on Steam and in the
  launcher: `<Name> - <what it does>`, for example `Bellows - Faster Start, Faster Game`.
- **The description:** Happy Dwarf Team plugins follow the
  [Workshop page convention](https://github.com/happy-dwarf-team/.github/blob/main/docs/workshop-pages.md):
  the title, the tone, the sections of the description and the FAQ. Start
  `workshop/description.md` from the template's skeleton.
- **The thumbnail:** generate it with
  [tools/workshop-thumbnail](https://github.com/happy-dwarf-team/.github/tree/main/tools/workshop-thumbnail)
  from your plugin's icon on this site, `src/assets/plugins/<plugin-id>.svg` in
  [anvil-website](https://github.com/happy-dwarf-team/anvil-website), with the two parts of
  the title. A plugin without an icon gets one here first, following the
  [icon rules](https://github.com/happy-dwarf-team/anvil-website/blob/main/DESIGN.md#plugin-icons),
  so the site and the Workshop show the same mark. Commit the result as
  `workshop/thumbnail.png`.

## Security

The Steam session lets whoever has it publish and update content for every Workshop item
your account can manage, not only this one. It does not contain your password or your Steam
Guard secret. The `pdx-ws`
[security notes](https://github.com/happy-dwarf-team/paradox-workshop-publish/blob/main/docs/guide/security.md)
explain what it allows, how to keep it safe and how to revoke it ("Deauthorize all devices"
in Steam Guard, or a new password).

## Example

[Bellows](https://github.com/happy-dwarf-team/bellows) is the reference plugin: it went from
the template through CI to the Workshop. See its
[`workshop/`](https://github.com/happy-dwarf-team/bellows/tree/main/workshop) folder,
`workshop.toml` and
[`workshop-publish.yml`](https://github.com/happy-dwarf-team/bellows/blob/main/.github/workflows/workshop-publish.yml).
