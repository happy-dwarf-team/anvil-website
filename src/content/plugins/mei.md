---
name: Mei
summary: Chinese, Japanese and Korean text for a translation mod, without the old DLL patch. UTF-8 and EU4DLL encodings, fonts, line breaks, pinyin search and typing.
tagline: Shows, wraps, searches and types the text of a Chinese, Japanese or Korean translation mod.
repo: https://github.com/happy-dwarf-team/mei
status: released
gameBuilds: ['eu4-1.37.5-steam-win64', 'eu4-1.37.5.2-gog-win64', 'eu4-1.37.5.0-gog-win64']
affectsGameplay: false
order: 40
workshop: '3832685486'
manifestPath: plugin.toml
---

Mei lets EU4 show the text of a Chinese, Japanese or Korean translation mod. **It does not
translate the game:** you need a translation mod as well.

For years this took a "double-byte" DLL patch (EU4DLL) in the game folder, which cannot be there
together with Anvil. Mei does the same job as an Anvil plugin.

## What you get

- **The text shows** in menus, tooltips, events and on the map. Translation packs made for EU4DLL
  work as they are. Names that a supplementary pack keeps in scripts show too, and saves keep them.
- **Long lines wrap.** Chinese and Japanese have no spaces, so the game had nowhere to break a
  line, and a long paragraph crashed it.
- **Fonts.** A translation mod's own fonts stay. Where the game would use its own fonts, Mei brings
  fonts made from Source Han Sans, with about 13,000 characters.
- **Search.** The province finder matches Chinese characters, full pinyin, initials and mixed
  input. The diplomacy country list uses the same search.
- **Typing.** Finished text reaches text fields, as an IME commits it. Backspace, the arrow keys,
  selecting, undo and paste work by character.
- **Save names.** A save keeps the country's name and the name you type, such as
  `奥斯曼1444_11_11.eu4`, instead of Latin letters (`aaa1444_11_11.eu4`).
- **Dates and battle titles** follow the translation's word order: the top bar shows `1719年3月17日`
  instead of `17 3月 1719`, and a battle is `Medine战役` instead of `战役 Medine`.
- **Family names first.** East Asian, Manchu and Hungarian rulers, heirs, advisors and generals
  show their family name first: `朱祁镇` instead of `祁镇 朱`, `爱新觉罗 玄烨` for the Manchu.
- **Steam status.** The Rich Presence text that Steam friends see reaches Steam in UTF-8, so a
  Chinese country name reads as it should (Steam only).

## Translation mods

Tested in the game with Mei's default settings ([Tested](#tested)):

| Translation mod | Language |
| --- | --- |
| [Chinese Language Mod for 1.37](https://steamcommunity.com/sharedfiles/filedetails/?id=2976470733) | Simplified Chinese |
| [Chinese Language Supplementary Mod for 1.37](https://steamcommunity.com/sharedfiles/filedetails/?id=1999055990), on top of the mod above | Simplified Chinese names |
| [Traditional Chinese for 1.37.5](https://steamcommunity.com/sharedfiles/filedetails/?id=2437805432) | Traditional Chinese |
| [Korean Language Mod - stability](https://steamcommunity.com/sharedfiles/filedetails/?id=2714934430) | Korean |

There is no Japanese translation for 1.37 on the Workshop. Mei's Japanese test text drew right.

## Install

Mei needs [Anvil](../../docs/install/) 1.22 or newer; take the latest. Anvil Manager 1.16 or
newer replaces EU4DLL for you ([below](#if-eu4dll-or-eu4-unicode-patch-is-installed)).

1. [Install Anvil](../../docs/install/) with Anvil Manager.
2. On Steam, subscribe to [Mei on the Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3832685486)
   and to your translation mod, and enable both in your playset. The Workshop item carries the
   plugin and its fonts. Then [approve it](../../docs/install-plugins/#from-the-steam-workshop).
3. On GOG, install it from the [Catalog page](../../docs/install-plugins/#from-the-catalog-page) of
   Anvil Manager. The plugin comes without its fonts there, as it does
   [from a zip](../../docs/install-plugins/#from-a-zip). The game reads them only from a mod, so
   make a small local mod. Without it, a translation mod's own fonts still work.
   1. Download `mei-fonts.zip` from the same
      [release](https://github.com/happy-dwarf-team/mei/releases/latest).
   2. Open `Documents/Paradox Interactive/Europa Universalis IV GOG/mod` (without ` GOG` on Steam).
      Extract the zip into a new folder there, `mei-fonts/gfx/fonts/mei/`.
   3. Next to the `mei-fonts` folder, make a text file `mei-fonts.mod` with these lines:

      ```
      name="Mei fonts"
      path="mod/mei-fonts"
      supported_version="v1.37.*.*"
      ```

   4. Enable **Mei fonts** in your playset in the Paradox launcher.

### If EU4DLL or EU4 Unicode Patch is installed

The old double-byte patch and Anvil both use `version.dll`, so they cannot run together. Anvil
Manager names the patch it finds and offers **Replace EU4DLL** (or **Replace EU4 Unicode
Patch**): it moves the patch's files to `anvil-legacy-backup` in the game folder, and uninstalling
Anvil can put them back ([how](../../docs/install/#if-eu4dll-or-eu4-unicode-patch-is-installed)).
Saves made with Mei show garbled names in a game with EU4DLL, so a multiplayer group switches
together.

## Settings

The defaults are set for translation mods, so nothing needs configuring. To change a setting, open
Mei in the [Anvil panel](../../docs/using-anvil/#the-anvil-panel) (`Ctrl+Shift+F12`) or edit
`anvil/data/mei/settings.toml`. Each setting applies at the next start.

| Setting | Default | What it does |
| --- | --- | --- |
| `utf8_localization` | on | Keeps the game's text in UTF-8 and draws it. Keep `search` on with it: the game's own search misses accented names |
| `utf8_scripts` | on | Reads script files and saves in UTF-8, so names from a supplementary translation mod show. Needs `utf8_localization` |
| `bundled_fonts` | on | Uses Mei's fonts where the game would use its own. Needs `utf8_localization` |
| `utf8_input` | on | Lets finished Chinese, Japanese and Korean text reach text fields |
| `utf8_save_names` | on | Saves keep the country's name and the name you type instead of Latin letters. Needs `utf8_localization` |
| `cjk_dates` | on | Dates and the titles of battles, sieges and occupations in the translation's word order. Needs `utf8_localization` |
| `name_order` | on | East Asian, Manchu and Hungarian rulers, heirs and consorts show their family name first. A family name a mod marks with `¿` comes first in any language, without the mark |
| `search` | on | Chinese and pinyin search |
| `typo_tolerance` | on | Full pinyin of 5 or more letters still matches with one letter wrong, missing or added, or two neighbours swapped |
| `fuzzy_pinyin` | off | zh/z, ch/c, sh/s, n/l, en/eng and in/ing match each other |

A `pinyin.txt` file in Mei's plugin folder adds readings to the search.

The module **Family names first for new people** (`mei.generated_names`, on, with `name_order`) puts the
family name first for new advisors, generals, mercenary leaders and rulers without a dynasty too. The
game keeps these names in saves, so Anvil pauses the module in ironman and multiplayer unless you allow
it ([multiplayer and ironman](../../docs/multiplayer-ironman/)).

With Anvil 1.20 or newer, the Anvil panel and Anvil Manager show these settings in your language:
French, German, Spanish, Simplified and Traditional Chinese, Japanese, Korean or Polish. Native
speakers have not checked these translations yet.

## Limitations

### Saves and multiplayer

- **A game without Mei shows Mei's names garbled.** With `utf8_scripts`, a save keeps names in
  UTF-8, which a game without Mei shows as Latin-1 letters. With `utf8_save_names`, a save's file
  name is UTF-8. A game with EU4DLL shows the names of saves made with Mei garbled; to go back to
  EU4DLL, use your old saves. Saves made with EU4DLL keep their names in Mei.
- **Mei changes no game files**, so the game's checksum stays the same.
- **Multiplayer was not tested.** Every player needs Mei, or the others see the names garbled. It
  was not checked whether names can reach the game's checks for out-of-sync games.
- **Ironman:** Mei stays on (it does not change gameplay), apart from the module **Family names first
  for new people**, which waits for your opt-in. In the tests, two games with the same
  seed, with and without `utf8_scripts`, differed only in the text of names.

### Text and fonts

- **A character that no font has** shows as `?`.
- **Japanese kanji** in Mei's own fonts take their Simplified Chinese shapes.
- **Fonts from your system:** EU4 Unicode Patch draws extra font atlases from your system's fonts
  while the game runs. Mei does not.
- **Korean battle titles** keep the game's order with the Korean Language Mod, which writes the
  battle prefix in its own letters. Korean dates follow the translation from Mei 0.8.1.
- **Name order** is not changed. That changes generated characters, so it
  would be a separate plugin.

### IME and text fields

- **No real IME was used.** The tests sent finished text to the window, so the candidate window
  was not checked. The text being composed does not show in the field: Mei does not draw it.
- **Not checked yet:** a text field of several rows, selecting with a mouse drag, and long play.

### Game builds

EU4 1.37.5 on Steam and the GOG builds 1.37.5.2 and 1.37.5.0. On any other build Anvil does not
load the plugin.

## Tested

In the lab, on one development machine, with Mei's default settings and Mei's fonts in a local mod.
Source: Mei's [test record](https://github.com/happy-dwarf-team/mei/blob/main/docs/testing.md) and
[changelog](https://github.com/happy-dwarf-team/mei/blob/main/CHANGELOG.md).

| Date (2026) | Game, Mei, Anvil | Translation | What was checked | Result |
| --- | --- | --- | --- | --- |
| 2–3 Nov | Steam 1.37.5; Anvil 1.8.0 | Chinese Language Mod | menu, country selection, map labels, messages; play from 1444 to 1446; pinyin search | all in Chinese and wrapped, no crash; `falanxi` finds 法兰西. Without Mei's line breaks the game crashed when the country selection opened |
| 2–3 Nov | Steam 1.37.5; Anvil 1.8.0 | Traditional Chinese | menu, country selection, map; pinyin search | in Traditional Chinese, wrapped; `yinggelan` finds 英格蘭 |
| 2–3 Nov | Steam 1.37.5; Anvil 1.8.0 | Korean Language Mod | menu and country selection | in Korean |
| 3 Nov | GOG 1.37.5.2; Mei 0.2's code; Anvil 1.9's | Chinese Language Mod | the same as on Steam | the same |
| 4 Nov | Steam 1.37.5 and GOG 1.37.5.2; Mei 0.3's code; Anvil 1.9 | Chinese Language Mod and its supplementary mod | names in scripts and saves | 229,719 script tokens decoded, none rejected; a binary ironman save with the old escapes loads; two seeded games with and without the conversion differ in names only |
| 4 Nov | Steam 1.37.5 and GOG 1.37.5.2; Anvil 1.9 | Chinese Language Mod and its supplementary mod | a text field: select, undo, redo, cut, copy, paste | each works by character |
| 9 Nov | Steam 1.37.5; Mei 0.5 | Chinese Language Mod | save names | the load menu lists and loads a Chinese-named save. Not tested in ironman or on GOG |
| 9 Nov | Steam 1.37.5; Mei 0.6 | Chinese Language Mod | dates and titles | the top bar, two battle titles and a siege title in Chinese order |
| 15 Nov | Steam 1.37.5; Mei 0.8.0; Anvil 1.23.0 | Chinese Language Mod and its supplementary mod | diplomacy country list | full pinyin, initials, mixed input and one typo find the countries |
| 15 Nov | GOG 1.37.5.2; Mei 0.8.0; Anvil 1.23.0 | Chinese Language Mod and its supplementary mod | top bar date | `1444年11月11日` |
| 15 Nov | Steam 1.37.5; Mei with [mei#73](https://github.com/happy-dwarf-team/mei/pull/73) (released in 0.8.1); Anvil 1.23.0 | Korean Language Mod | top bar date | `1444년 11월 11일` (Mei 0.8.0: `11 11월 1444`) |

## Credits and the name

Mei uses the text, search and input code of
[EU4 Unicode Patch](https://github.com/YozoraTempest/EU4-Unicode-Patch) by VulonLok (MIT), built
unchanged from its source, with our thanks. Mei runs it on Anvil instead of the old DLL patch.

銘 (*mei* in Japanese) is the signature a swordsmith cuts into the tang of a blade. 铭 (*míng*) in
Chinese and 銘 (*myeong*) in Korean mean "inscription", one character that all three languages
share.
