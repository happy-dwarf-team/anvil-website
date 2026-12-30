---
title: Is it safe?
description: What Anvil and its plugins can do on your computer, how to check a download yourself, and what to do when Windows or an antivirus objects.
---

Anvil loads native plugins into EU4, so this is a fair question. This page says what runs on
your computer, how you can check each file yourself, and what to do when Windows or an
antivirus objects.

## What runs on your computer

- **Anvil** is a `version.dll` next to `eu4.exe`. Windows loads it with the game; it forwards
  every call to the system `version.dll` and loads plugins. From Anvil 1.29 that file is a small
  loader, which starts the Anvil version in `anvil/versions/`. `eu4.exe` and the game files are
  never changed, and [uninstalling](../install/#uninstall) puts the game back at once.
- **Anvil's crash helper** (from Anvil 1.29) is `anvil-crash.exe` in `anvil/versions/<version>/`, a
  small program without a window. Anvil starts it with the game, and it ends with the game. It waits for a crash to write
  the [crash report's](../troubleshooting/#crash-reports-and-safe-mode) minidump from outside the
  game, and notes how the start ended. It comes in the same zip and package as `version.dll`.
- **A plugin** is native code that runs inside the game with the same rights as the game,
  like any program you install. Anvil is not a sandbox: it does not limit what a plugin can
  do on your computer. Only install plugins from authors you trust.

## What keeps you in control

- **Nothing runs from a mod without your approval.** A plugin that comes with a mod loads only
  after you approve it, and the approval covers exactly those files by their SHA-256 hash. A
  new version waits for you. See [Plugins from mods](../plugins-from-mods/).
- **The team's list approves only if you turn it on.** The Anvil team keeps a list of exact
  plugin versions, by the SHA-256 of their folder. Each version is checked against a published
  [review checklist](https://github.com/happy-dwarf-team/anvil/blob/main/catalog/REVIEW.md) for
  malice and for doing what it declares; the team's own plugins joined at the versions current
  when the list began, without a separate review. From Anvil 1.29, with **Approve from the team's
  list** on (off by default), a listed version from a mod loads without asking you. It is not a
  safety guarantee, and it covers the plugin's own folder, not the rest of its mod. See
  [The team's list](../plugins-from-mods/#the-teams-list).
- **Warnings about withdrawn and harmful versions.** From Anvil 1.29 the Manager and the panel
  warn about a plugin whose version the team withdrew or knows to be harmful, whoever approved
  it, a plugin you installed yourself included. Anvil never revokes or removes a plugin by itself.
  The one exception: a version the team marks as harmful, with evidence of malice, is held and
  does not load, until you choose **Load it anyway…** in the Manager. See
  [Withdrawn and harmful versions](../plugins-from-mods/#withdrawn-and-harmful-versions).
- **You see a plugin before it is installed.** The Manager shows its name, authors, whether it
  changes gameplay, and whether it fits your game build. From Anvil 1.29 the approval prompt and
  the zip dialog say where its files come from, and "changes the game" or "doesn't change the
  game" reads **Its own claim: …** unless the version is on the team's list or part of Anvil:
  nobody checked it, and a plugin that says it does not change the game is not kept out of
  ironman and multiplayer.
- **Administrator rights for one step only.** The Manager runs with your rights. From Anvil 1.29,
  when Windows refuses it access to the game folder, **Retry as administrator** runs only that
  step as administrator, in a copy of the Manager without a window that checks the step again;
  the Manager you use keeps your rights. Before 1.29 the whole Manager started again as
  administrator.
- **The Manager's catalog pins each file.** A plugin from the **Catalog** page is installed only
  if its SHA-256 equals the one in the list, and each release in the list had its size, hash
  and build attestation checked when it was added.
- **Nothing happens on the network unless you say so.** The Manager and the game look for a newer
  Anvil only with your yes, when one of them asks. From Anvil 1.29 they then read the release the
  Anvil team pinned (a file on GitHub) once per start. They download it when you click **Update
  now** or **Update to …**, or without a click if you chose **Update automatically**; it comes from
  the team's mirror `dl.happydwarf.dev` or from GitHub, and it is installed only if its size and
  SHA-256 match the pin. Before 1.29 the check only showed a link. A plugin is downloaded only when
  you click.
- **The team's signature.** From Anvil 1.29, Anvil and the Manager carry the Anvil team's public
  signing keys and read the pin, the catalog and the team's list only when the team's signature on
  them verifies. The private keys are not on GitHub, so someone who could change the files there
  still could not sign them.
- **What the checks send.** With the same yes, the Manager from Anvil 1.15 also reads the list of
  the team's plugins from GitHub when it starts, to show which installed plugins have an update;
  from 1.29 the game reads it too, and the Manager reads the team's list, to warn about withdrawn
  versions. With **Approve from the team's list** on (1.29), the Manager and the game read the
  team's list from GitHub each time they start. GitHub sees your address, when you start and the
  program's version, not which plugins or mods you have.
  A [benchmark report](../benchmark-privacy/) leaves your computer only when you click **Send**
  after seeing it.

## Check a download yourself

You can check any Anvil or plugin file from GitHub in two ways. Neither needs our word.

**1. Compare the SHA-256.** It shows that you have the same file as the release. The hash is
under **Check this file** below each download button on this site, and in `SHA256SUMS.txt` of the
release. In PowerShell:

```powershell
Get-FileHash .\AnvilManager.exe -Algorithm SHA256
```

**2. Verify the build attestation.** It shows that GitHub Actions built this file in the
project's public repository, and from which commit. It needs the
[GitHub CLI](https://cli.github.com/):

```powershell
gh attestation verify .\AnvilManager.exe -R happy-dwarf-team/anvil
```

| Project | `-R` | File |
| --- | --- | --- |
| Anvil | `happy-dwarf-team/anvil` | `AnvilManager.exe`, `anvil-windows-x64.zip` |
| Bellows | `happy-dwarf-team/bellows` | `bellows-windows-x64.zip` |
| Hamweard | `happy-dwarf-team/hamweard` | `hamweard-windows-x64.zip` |
| Hoard | `happy-dwarf-team/hoard` | `hoard-windows-x64.zip` |
| Mei | `happy-dwarf-team/mei` | `mei-windows-x64.zip` |
| Tongs | `happy-dwarf-team/tongs` | `tongs-windows-x64.zip` |

A file that passes came from that repository's release workflow, and you can read the source
of that commit. It does not prove that the code is free of bugs.

A Workshop item has no attestation of its own. The release workflows of Bellows, Hamweard,
Hoard and Tongs upload the checked release zip to it; to check by hand, take the zip from GitHub instead.

The [Chinese install page](../../zh-cn/install/) also links a copy of `AnvilManager.exe` and
`SHA256SUMS.txt` at `dl.happydwarf.dev`, our mirror on Cloudflare for players who reach GitHub
slowly. Anvil's release workflow copies both files there from the GitHub release and checks that
their SHA-256 matches, so the mirror's file has the same hash and passes the same attestation
check as the one from GitHub. The mirror's `SHA256SUMS.txt` comes from the mirror too, so to check
the mirror itself, compare the file with the hash on GitHub or on this site.

## Why Windows warns

Anvil's files are not code-signed, and this is not planned
([#157](https://github.com/happy-dwarf-team/anvil/issues/157)). Your browser or SmartScreen may
therefore warn about `AnvilManager.exe` the first time; see
[If Windows warns about the file](../install/#if-windows-warns-about-the-file).

## If your antivirus objects

Anvil is a proxy `version.dll`, and plugins change game code in memory. Both are patterns that
antivirus heuristics can flag.

1. **Check the file first.** Download it again from the
   [release](https://github.com/happy-dwarf-team/anvil/releases/latest) and compare the
   SHA-256, or verify the attestation. If it does not match, do not run it, and
   [tell us](https://github.com/happy-dwarf-team/anvil/security/advisories/new).
2. **If it matches,** it is the file we published. Restore that one file in your antivirus and
   allow only that file. In Microsoft Defender this is in **Protection history**.
3. **Report the false positive,** which helps the next player. For Microsoft Defender use the
   [WDSI submission page](https://www.microsoft.com/wdsi/filesubmission) (it needs a Microsoft
   account): send the file, choose *incorrectly detected as malware*, and give the detection
   name. Other vendors have a form of their own.
4. **Tell us** in an [Anvil issue](https://github.com/happy-dwarf-team/anvil/issues/new/choose)
   with the antivirus, its version and the detection name, so we can see when it happens.

## Report a security problem

Please do not open a public issue. Report it privately on the project's **Security** tab; each
project's `SECURITY.md` says what it covers. Anvil's is
[here](https://github.com/happy-dwarf-team/anvil/blob/main/SECURITY.md).
