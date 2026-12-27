<p align="center"><img src="docs/images/banner.jpg" alt="Deep Rock Galactic Save Lab: edit your Steam save, right in the browser"></p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-browser-ffab00" alt="Platform: browser">
  <img src="https://img.shields.io/badge/saves-Steam-2b2d31" alt="Steam saves">
  <img src="https://img.shields.io/badge/up%20to-Season%2007-2b2d31" alt="Up to Season 07">
  <img src="https://img.shields.io/badge/languages-6-2b2d31" alt="6 languages">
  <img src="https://img.shields.io/badge/license-GPL--3.0-2b2d31" alt="GPL-3.0 license">
</p>

<p align="center">
  <b>English</b> · <a href="README.it.md">Italiano</a><br>
  <a href="#what-it-does">What it does</a> ·
  <a href="#how-to-use-it">How to use it</a> ·
  <a href="#questions-and-answers">Questions</a> ·
  <a href="#for-developers">Developers</a> ·
  <a href="#credits">Credits</a>
</p>

<p align="center">
  <a href="https://dsc.gg/chillinroom"><img src="https://img.shields.io/badge/Discord-Chillin%27%20Room-5865F2" alt="Discord: Chillin' Room"></a>
  <a href="https://ko-fi.com/francy02"><img src="https://img.shields.io/badge/Support%20me%20on%20Ko--fi-72a4f2" alt="Support me on Ko-fi"></a>
</p>

**Deep Rock Galactic Save Lab is a free save editor for the Steam version of Deep Rock
Galactic**, up to **Season 07: Contingency Protocol**. It works in the browser: nothing to
install, and your save never leaves your device.

**[Open Save Lab](https://francy02.github.io/DeepRockGalacticSaveLab/)**

> [!WARNING]
> **Keep a copy of your original save** before you replace it. Close the game first, so that
> it does not write over the edited file.

## Screenshots

| Resources | A page for each dwarf |
|:---:|:---:|
| ![Credits, minerals and ingredients](docs/images/resources.png) | ![Level, promotion and weapons of the Driller](docs/images/dwarf.png) |

## What it does

- **Resources.** Credits, minerals, brewing ingredients and everything you need to forge.
- **Dwarves.** Each one has its own page: level, promotion, weapons, grenades, tools,
  appearance and statistics.
- **Weapons.** Buy weapons, grenades and upgrades, and raise their maintenance level.
- **Overclocks.** Add the schematics, then forge them in the game.
- **Collection.** Cosmetics, victory poses, pickaxe parts and Abyss Bar drinks.
- **Profile.** Performance Pass, games and hours played, Jetty Boots leaderboard.
- **You see it before you save it.** Review the changes, then download an edited copy.
- **It speaks your language.** English, [Italian](https://francy02.github.io/DeepRockGalacticSaveLab/it/),
  [German](https://francy02.github.io/DeepRockGalacticSaveLab/de/),
  [French](https://francy02.github.io/DeepRockGalacticSaveLab/fr/),
  [Spanish](https://francy02.github.io/DeepRockGalacticSaveLab/es/) and
  [Brazilian Portuguese](https://francy02.github.io/DeepRockGalacticSaveLab/pt-br/). The
  names of items, cosmetics and statistics stay in English.

## How to use it

1. In Steam, open the installation folder of the game and go to `FSD/Saved/SaveGames`.
2. Copy the file that ends in `_Player.sav` somewhere safe.
3. Open [Save Lab](https://francy02.github.io/DeepRockGalacticSaveLab/) and drop the file
   on the page.
4. Change what you want, then choose **Review and download**.
5. With the game closed, put the new file in place of the old one, with the same name.

## Questions and answers

<details>
<summary><b>Is my save uploaded somewhere?</b></summary>

No. The page reads and edits it on your device.
</details>

<details>
<summary><b>Can I unlock paid DLC?</b></summary>

No. Items of the paid DLC are never offered.
</details>

<details>
<summary><b>Why can I not add overclocks?</b></summary>

Forge at least one schematic in the game first: before that, the save has no inventory to
add them to.
</details>

<details>
<summary><b>Does it work with Xbox or Game Pass saves?</b></summary>

It was made for the `.sav` files of the Steam version.
</details>

<details>
<summary><b>Something went wrong. What do I do?</b></summary>

Put your copy of the original save back. Then open an [issue](../../issues) with the message
you see, your browser and the season of the game.
</details>

## For developers

<details>
<summary><b>Build it</b></summary>

With Node.js 22 or newer:

```bash
node tools/build_web.mjs dist/web
```

Serve `dist/web` with any local HTTP server to try it. The
[GitHub Pages workflow](.github/workflows/pages.yml) builds, tests and publishes every change
to `main`.
</details>

<details>
<summary><b>Run the tests</b></summary>

```bash
node --test tests/*.test.mjs
```
</details>

<details>
<summary><b>Update the catalog of the game</b></summary>

The data is in [game_data.json](game_data.json). [tools/README.md](tools/README.md) explains
how to update it from an installed copy of the game.
</details>

## Credits

- The save format and the catalog build on
  [AnthonyMichaelTDM's DRG Save Editor](https://github.com/AnthonyMichaelTDM/DRG-Save-Editor),
  [robertnunn's original project](https://github.com/robertnunn/DRG-Save-Editor) and
  [Xeltra233's Season 07 work](https://github.com/AnthonyMichaelTDM/DRG-Save-Editor/pull/124).
- [MrMarble's DRG Editor](https://github.com/MrMarble/drg-editor) inspired the browser
  workflow. The images of the game in [web/img](web/img) are resized from its assets.
- The palette and the type are inspired by the
  [official site of the game](https://www.deeprockgalactic.com/).
  [Raleway](web/raleway-OFL.txt), [Abel](web/abel-OFL.txt) and
  [Barlow Condensed](web/barlow-condensed-OFL.txt), which stands in for the site's licensed
  Rift Soft headings, are under the SIL Open Font License.
- The [GitHub icon](https://fontawesome.com/icons/github?f=brands&s=solid) is from Font Awesome
  Free by Fonticons, Inc., under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The
  pickaxe and save icons were drawn for this project.

## Community and support

- **[Chillin' Room](https://dsc.gg/chillinroom)** is my Discord server: come and say hello.
- Save Lab is free. If you like it, you can [support me on Ko-fi](https://ko-fi.com/francy02): it unlocks nothing,
  but it helps.

## Legal

- Save Lab is an independent project, **not affiliated with Ghost Ship Games**.
- The resource, class, promotion, forge, equipment and statistics images are Deep Rock
  Galactic artwork © Ghost Ship Games.

### License

Save Lab is maintained by [Francy02](https://github.com/Francy02). It is free software under
the [GNU General Public License, version 3](LICENSE): you can use it, change it and share it.
If you share a version of yours, share its source code too, under the same license.
