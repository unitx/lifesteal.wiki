# v2.15

## GAME BREAKING
The addon core systems were remade for various reasons, with the change all settings will be reset to their defaults, and banned/spectator player data will be lost! As a fix when you apply the pack click settings.

<div style="text-align: center;">
  <figure style="display: inline-block; text-align: center; margin-right: 10px;">
    <img src="https://github.com/unitx/addon-media/blob/main/lifesteal/apply_pack.png" style="display:  width="150" height="150" />
  </figure>
</div>

Then slide the resolution slider to (Port banned/spectator players from old system to new system).

<div style="text-align: center;">
  <figure style="display: inline-block; text-align: center; margin-right: 10px;">
    <img src="https://github.com/unitx/addon-media/blob/main/lifesteal/resulations.png" style="display: width="300" height="300" />
  </figure>
</div>

This will enable extra code in the addon which will port code from the old system to the new system, keeping your banned and spectator players if you used a previous version of this pack. Note the settings will still be reset.

## Required experiments/files
lifesteal v2.15 (experiments: none)

lifesteal withdraw command v2.15 (experiments: BETA-apis)

lifesteal v2.15 (file: player.json)

## Changelog
Addon's code has been overalled to use newer addon mechanics and to reduce the amount of work needed to add new features.

Updated player.json file to v1.21.62

Revive Beacon now uses an indirect texture to allow texture packs to change the obsidian and glass textures of the block. Revive beacon now produces correct sound effects. Revive beacon now produces a beacon beam matching the vannila beacon beam. A new toggle has been added to disable these effects in (main settings).

Natural regenerating health game rule has been added to the (main settings).

As requested lightning now strikes 3 blocks above the player after the player's final death, with an option in (extra settings). 

As requested if a player is not able to hold a heart, the heart will drop to the ground. An additional setting has been added to (extra settings) to make all hearts drop this way.   

A new setting has been added to (extra settings) to make hearts only have a chance to drop/transfer.

A setting has been added to (extra settings) to allow campfires to affect players with regeneration when a player is within 3 blocks of a campfire. 

A new setting has been added to (extra settings) to make players respawn with a random number of hearts after being revived by another player.

A new (custom recipes) menu has been added to allow you to make custom recipes through floor crafting.

The revive menu has been overalled making it easier to revive players, with extra options for admins.

A new item called the hearty apple has been added.

As requested a new scoreboard named "lifesteal:maxhealth" has been which tracks player's max number of hearts for players who are making their own systems. 

Addon now has new promo art and a full wiki with gifs showing mechanics. 