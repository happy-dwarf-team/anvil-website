---
title: Plugins from mods
description: Why Anvil asks you to approve a plugin that comes with a mod, what the approval covers, and the special cases.
---

A mod can carry Anvil plugins, on the Steam Workshop or in your mod folder. When you enable such
a mod, Anvil finds its plugins at the next start, but loads none of them until you approve it, or,
from Anvil 1.29, until [the team's list](#the-teams-list) does, if you turned that on.

The steps are on [Install plugins](../install-plugins/#from-the-steam-workshop). This page says
why Anvil asks, and covers the special cases. Plugins in `anvil/plugins/` need no approval.

## Why approval

A plugin is native code that runs inside the game, with the same rights as the game. A mod can be
updated by its author at any time, so Anvil never loads plugin code you have not seen:

- An approval covers exactly the files you approved, by their SHA-256 hash.
- Anvil loads the plugin from its own copy of those files, and checks the hash again right before
  it loads the DLL. If the mod's files change, Anvil keeps the copy you approved.
- A new version waits for your approval. The version you approved keeps running until then, also
  when the new one is broken.

The prompt shows the plugin's name, authors, version, the mod it comes with, whether it changes
gameplay, how many game addresses it uses, its hash and its repository. From Anvil 1.22 one
approval covers all of the plugin's modules. The name, the authors and the repository are what
the mod says, and Anvil cannot check them. Only approve plugins from authors you trust.

From Anvil 1.29 the prompt is laid out as a card that says where the files come from: on the
Anvil team's list, with the list's repository and commit; not on the list, with the repository the
plugin names, unchecked; withdrawn; known to be harmful; or an update that is not listed yet. Short
facts follow: whether it changes the game, its modules and the places of the game's code it hooks.
Outside the team's list, whether it changes the game reads **Its own claim: …**: nobody checked
it, and a plugin that says it does not change the game is not kept out of ironman and
multiplayer. **Details** holds the id, the mod and the full hash, and the plugin's entry on the
**Plugins** page lists its modules.

From Anvil 1.12 the Manager warns when a mod uses the id, name or repository of a catalog plugin
and is not its Workshop item. From 1.29 the panel in the game warns too, when a mod uses the id or
repository of a plugin on the team's list and is not the Workshop item the list names. The
warning changes nothing else: you can still approve.

## Where to approve

- **In the game:** in the Anvil panel (`Ctrl+Shift+F12`), select the plugin under **From mods** on
  the **Plugins** tab, click **Approve...** and confirm. The game is never paused.
- **Before you play:** under **From mods** on the **Plugins** page of `AnvilManager.exe`. The Manager reads your playset
  again and approves the plugin only if the mod still has the version it showed you.

Either way the plugin loads at the next start.

## Revoke an approval

On the panel's **Plugins** tab or the Manager's **Plugins** page, select the plugin and click **Revoke approval...**. From the next
start the plugin no longer loads, and Anvil removes its copy. Disabling the mod in the launcher
also stops its plugins, but keeps the approval for when you enable the mod again.

## The team's list

From Anvil 1.29 the Anvil team keeps a list of exact plugin versions, each by the SHA-256 of its
folder: the team's own plugins at the versions current when the list began, and later versions
after a review against its
[checklist](https://github.com/happy-dwarf-team/anvil/blob/main/catalog/REVIEW.md). A reviewed entry
says that the team checked that version for malice and for doing what it declares; the versions
the list began with joined without that review. It is not a safety
guarantee, and it covers the plugin's own folder, not the rest of the mod.

**Approve from the team's list** is off until you turn it on: on the Manager's **Plugins** page or
the panel's **Plugins** tab, click the **From mods** header and use the switch on its page. It
asks first. With it on:

- The Manager when it starts, and the game when it reaches the main menu, read the list from
  GitHub and approve the listed versions that wait, from any enabled mod. A plugin the game
  approves loads from the next start, and the notice offers **Restart game…**. Without the panel
  (OpenGL, safe mode, the panel turned off) only the Manager approves.
- An update that is not listed yet waits for you, the version you approved keeps running, and the
  notice says that it "isn't on the team's list yet". You can still approve it yourself.
- The list never approves a withdrawn version, never chooses between two mods with the same
  plugin, and never approves a plugin from a mod again after you revoked it yourself, until you
  approve it by hand.
- Its approval is like yours: it decides only whether the plugin loads. A plugin that changes the
  game still stays out of ironman and multiplayer until you allow it there.
- When GitHub cannot be reached, or the list lacks the Anvil team's signature, it approves nothing,
  and the **Plugins** page says so.
- Turning it off keeps the approvals it made; revoke them one by one if you want.

A plugin the list approved has a shield in the list, and its entry says **Approved by the team's
list**. After you approve a listed version yourself, the Manager and the panel offer to turn the
switch on. Tried in the game with Mei from the Workshop (single player); the Manager's approvals
only in tests.

## Withdrawn and harmful versions

From Anvil 1.29 the team can withdraw a listed version, with its reason: a security problem, a
crash, a broken game or another one. A version with evidence of malice is marked **known to be
harmful**. The Manager and the panel warn about such a version whoever approved it, also a plugin
you put in `anvil/plugins` yourself. They warn from the copy of the list that came with Anvil, and
from a newer one once they read it from GitHub.

- The **Plugins** page has a **Needs a look** strip above the list, with the plugins that wait for
  you and those withdrawn or harmful. The Manager's sidebar and the panel's tab count them.
- At each start the game shows one notice, such as **Anvil · 2 plugins need a look**, with **Review**,
  until you resolve each warning. With notifications off it still shows security problems and
  harmful versions.
- In the plugin's entry you choose: **Revoke…** (for a plugin you installed yourself **Disable**,
  **Remove**, or **Update** when the catalog has a newer version), or **Keep using it**, which
  stops the notice at start and is not offered for a harmful version. Anvil never revokes or
  disables a plugin by itself.
- Approving a withdrawn version takes **Approve anyway**, and for a harmful one also a ticked box.
  The Manager's **Catalog** page does not install a version the team withdrew.

A version known to be harmful is **held**: from the next start Anvil does not load it, nor a plugin
that needs it, and a notice says so, also with notifications off. Its entry says **known to be
harmful · not loaded**. To load it anyway, click **Load it anyway…** in the Manager and tick "I
know it's harmful and want to load it anyway"; **Stop loading it** takes that back. The panel in
the game offers neither, as a plugin in the game could press it. If the team takes its mark back,
the plugin loads again with its approval as it was. A hold does not undo what the plugin did while
it ran. The hold comes from the copy of the list that came with your Anvil, or from a newer one read
from GitHub with the Anvil team's signature.

Tried in the game with a hold written by hand for a test plugin (single player). Withdrawals and
holds that come from the list itself were tried only in tests.

## Special cases

- **The same plugin in two mods:** neither loads until you approve one of them. That approval ties
  the id to that mod.
- **A plugin you installed yourself wins:** a plugin in `anvil/plugins/` with the same id is used
  instead of every mod's copy, and `anvil/anvil.log` names the mods it hides.
- **Local mods** (folders in `Documents/Paradox Interactive/Europa Universalis IV/mod`, or
  `Europa Universalis IV GOG/mod` for a GOG game) are approved the same way as Workshop mods.
- **The approved copy is missing:** Anvil makes it again from the mod's files at the next start
  and checks it against the hash you approved. From Anvil 1.24, if it cannot make the copy, the
  plugin fails at that start with the reason (`cannot make its approved copy: …` in the log), and
  so do the plugins that need it. From Anvil 1.26 the same goes for a copy whose files changed,
  for example a damaged file on the drive: Anvil checks the copy against your approval at each
  start and makes it again while the mod still has the approved files. If the mod's files changed
too, the plugin waits for your approval again.
- **A Workshop update while the game starts:** from Anvil 1.26, Anvil reads a plugin's
  `plugin.toml`, its symbols and its settings from the same bytes it hashed, with the files locked.
  An update in the middle of a start cannot pair the plugin you approved with files you did not.
- **`anvil/map_modes/`** in a mod holds [map modes from files](../plugins/map-mode-files/)
  (Anvil 1.26), not a plugin: it needs no approval.
- **Anvil's own plugins:** from Anvil 1.29 a mod cannot bring a plugin with the id of one of
  Anvil's standard plugins, such as `anvil-game`; such a folder never loads.
- **Safe mode** loads no plugins from mods. A safe start that leaves out only the plugins that
  crashed (Anvil 1.29) loads the others, from mods too.
- **Zipped mods** cannot carry plugins.

Your approvals, and from Anvil 1.29 the holds of harmful versions, are listed in
`anvil/trust.toml`. You do not need to edit it.

Writing a plugin? [Publish your plugin on the Steam Workshop](../plugins/workshop/) shows how it
gets into a mod.
