<div align="center">

<img src="images/forevercore-banner.png" alt="ForeverCore - SelfBot Remaster" width="860">

# SelfBot Remaster

**Your character fights, you keep control.**

![Status](https://img.shields.io/badge/status-early%20beta-D9822B)
![For](https://img.shields.io/badge/for-ForeverCore-0078D6)
![License](https://img.shields.io/badge/license-GPL--2.0-8E6CC8)

</div>

A helper for your own character on servers that allow it. It plays the rotation, and you decide where to go. Your character is never turned into a bot.

An optional module for [ForeverCore](https://github.com/Karrz1/ForeverCore), a server for WoW Forever.

## What it does

| | | |
|---|---|---|
| 🗡️ | **All nine classes** | Finds the right rotation from your talents, as damage dealer, tank or healer |
| 📝 | **Your own rotations** | Write, import and share rotations. 36 ready-made ones are included |
| 🎮 | **You steer** | After you press a movement key the self bot does not move or turn you for a moment |
| 🔥 | **Stays alive** | Steps out of ground effects, uses potions, eats and drinks |
| 🖥️ | **Selfbot Panel** | Client add-on in 12 languages |

## Commands

| Command | Who | Effect |
|---|---|---|
| `.selfbot on` | players | starts the self bot |
| `.selfbot off` | players | stops it at once |
| `.selfbot status` | players | shows what is switched on |
| `.selfbot help` | players | lists all commands |

## What it needs

- The LazyKey module in the version of the branch [dev-ForeverCore](https://github.com/OxideGer/ForeverCore/tree/dev-ForeverCore), which this module builds on

## Install

1. In your ForeverCore source folder, get the module:

   ```
   git clone https://github.com/OxideGer/ForeverCore-SelfBotRemaster.git src/modules/SelfBotRemaster
   ```

2. Configure with the module and build the worldserver:

   ```
   cmake -DBUILD_LAZY_KEY=1 -DBUILD_SELFBOT_REMASTER=1 ...
   ```

3. In `worldserver.conf.d`, rename `selfbot_remaster.conf.dist` to `selfbot_remaster.conf` and set:

   ```ini
   SelfBotRemaster.Enable = 1
   ```

Copy the folder `sql` of this repository into the ForeverCore source, so the updater finds it. Copy `Addon/ForeverCoreSelfbotPanel` to `Interface/AddOns` of the client. The updater creates two tables in the characters database.

## State

Rules and rotations are covered by unit tests. The test in the game client is not finished, see [STATUS.md](docs/selfbot-remaster/STATUS.md).

- No questing or levelling on its own, by design
- The client keeps add-ons from sending in battlegrounds and boss fights. The quick bar of the panel is made for that
- Off in battlegrounds unless `AllowInBattlegrounds = 1`

## More details

- [SelfBotRemaster](docs/selfbot-remaster/CONCEPT.md)

The notes in the module folders come from the ForeverCore source. Where they differ about testing, this page is newer.

## Credits and license

Made by Tempritscher (OxideGer) with the help of Claude Code.

Licensed under the [GNU General Public License, version 2](LICENSE), like TrinityCore and ForeverCore.

<sub>An unofficial fan project. Not affiliated with or endorsed by Blizzard Entertainment. World of Warcraft is a trademark of Blizzard Entertainment, Inc.</sub>
