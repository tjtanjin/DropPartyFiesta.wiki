# Overview

Welcome to the plugin tutorial for **DropPartyFiesta**, your all-in-one plugin for throwing the most engaging and varied drop parties for your players! The plugin currently supports 5 ways to throw drop parties:
- Throw drop party at pre-defined locations (players pick up items shot from locations)
- Throw drop party at player location (players pick up items shot from a player)
- Throw drop party in chat (players click on a message for items)
- Throw drop party with mobs (players attack the mob for items)
- Throw drop party into inventories (items drop into online player inventories)

Note: For most use-cases, you have no need to touch config files at all. The default `config.yml` is good enough for most cases while party-specific configurations can be managed via an in-game UI! The available configuration options are also clearly listed within the in-game editor.

# Initial Setup

The initial setup of the plugin is very simple. By default, the plugin works out of the box and you can start throwing an example party in-game. Simply **[download the JAR file from spigot](https://www.spigotmc.org/resources/quicktax.96495/)**, drop it into your server and do a quick restart!

# General Configurations

General options are found at the very top of `config.yml` under the **General Configurations** section and the fields are as listed below:
```
lang-file: en.yml
location-drop-enabled: true
player-drop-enabled: true
mob-drop-enabled: true
chat-drop-enabled: true
inventory-drop-enabled: true
```
The plugin comes default with the English language. However, you can easily create a file in another language, drop it within the `lang` folder of the plugin and then update the `lang-file` field above in your `config.yml` to use the new file.

For the rest of the 5 options, they correspond to each of the possible drop party types. By default, all are enabled but if you are super particular about performance, disabling those that you do not use may help a bit. Note that performance impact is really **minimal, if not none** so don't expect disabling drop parties to change anything much.

# Sound & Particles Configurations 

The sound & particles section can be found within the **Sound & Particles Configurations** section. The fields provided are as listed below:
```
drop-sound: ENTITY_PLAYER_LEVELUP
sound-types:
  - ENTITY_FIREWORK_ROCKET_LAUNCH
effects:
  - VILLAGER_HAPPY
points-particle: SOUL_FIRE_FLAME
```
The `drop-sound` determines the sound played when a drop party is started. This can be a good way to alert your players who are alt-tabbed but have sound enabled when a party is being thrown.

The `sound-types` and `effects` determine the selection list of sound/effects that can be configured when items are being thrown. This selection list is used when configuring parties via the in-game UI.

Lastly, `points-particle` is used to show where you have set the locations to throw drop parties. It can be toggled on and off via the `/dp togglepoints <party>` command in-game.

# Miscellaneous Configurations

There are 2 miscellaneous configurations that are as below:
```
max-inv-pages: 10
parties-per-page: 10
```
The max-inv-pages determines the number of pages of inventories for putting the drop party items when using the in-game UI editor. By default, this is set to 10 but you can increase this limit if you are creating a massive drop party.

# Commands & Permissions

The plugin comes with the following permissions and their associated commands/actions:

**Permission Nodes Recommended for Players:**
- `None` (players should not be able to throw drop parties or they could give themselves unlimited items)

**Permission Nodes Recommended for Admins:**
- `dpfiesta.*` (gives access to all commands)

- `dpfiesta.create`
  - Command: /dp create <party>
  - Description: creates a drop party

- `dpfiesta.edit`
  - Command: /dp edit <party>
  - Description: edits a drop party

- `dpfiesta.delete`
  - Command: /dp delete <party>
  - Description: deletes a drop party

- `dpfiesta.clone`
  - Command: /dp clone <existing_party> <new_party>
  - Description: clones a drop party

- `dpfiesta.list`
  - Command: /dp list
  - Description: lists all parties

- `dpfiesta.setpoint`
  - Command: /dp setpoint <party>
  - Description: sets location for a party based on where you are looking at

- `dpfiesta.unsetpoint`
  - Command: /dp unsetpoint <party>
  - Description: unsets location for a party based on where you are looking at

- `dpfiesta.unsetallpoints`
  - Command: /dp unsetallpoints <party>
  - Description: unsets all locations for a party

- `dpfiesta.togglepoints`
  - Command: /dp togglepoints <party>
  - Description: toggles particles to visualize locations for a party

- `dp.help`
  - Command: /dp help
  - Description: shows all commands

- `dp.reload`
  - Command: /dp reload
  - Description: reloads the plugin

- `dp.throw.*`
  - Command: /dp throw
  - Description: throws all types of drop parties

- `dp.throw.location`
  - Command: /dp throw location <party>
  - Description: throws location drop parties

- `dp.throw.player`
  - Command: /dp throw player <player> <party>
  - Description: throws player drop parties

- `dp.throw.mob`
  - Command: /dp throw mob <mob> <party>
  - Description: throws mob drop parties

- `dp.throw.chat`
  - Command: /dp throw chat <party>
  - Description: throws chat drop parties

- `dp.throw.inventory`
  - Command: /dp throw inventory <party>
  - Description: throws inventory drop parties

- `dp.stop`
  - Command: /dp stop <name>
  - Description: stops drop party (if name is not provided, stops all drop parties)