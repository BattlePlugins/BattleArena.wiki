= Valid Options =
== Prerequisite Options == 
Options that are valid preReqs:
* noInventory : Players can not join or be teleported into the arena if they have items.
* needArmor : Players need to have armor to join or be teleported in
* needItems : Players will need items to join, needs a list under items:
* money=&lt;money> : Charge money for players to join this type of match/event.
* sameWorld : Players will need to be in the same world as the arena to join
* withinDistance=&lt;x> : make players be within x blocks of the arena in order to join (based off of the arena spawnpoints)
* levelRange=&lt;range> : Only allow players that have the specified levels to join.  Example levelRange:10+ <- only allow players that have 10 or more levels to join (Works with Heroes classes)

=== Example ===
An example that will save/restore a players inventory, charge them 10 money, and only allows players to join between levels 2 and 10.
<pre>
skirmish:
    preReqs:
        options: [money=10, levelRange=2-10]
    onEnter:
        options: [storeAll]
    onLeave:
        options: [restoreAll]
</pre>

An example that will require players to bring in their own equipment that will charge them 10 money. They will also have to have at least a diamond sword and a bow with 16 arrows. They will take whatever they get from the loser.

<pre>
skirmish:
    preReqs:
        options: [money=10, levelRange=2-10, needItems]
        items:
            - diamond_sword: 1
            - bow: 1
            - arrow: 1
    onEnter:
        options: []
    onLeave:
        options: []
</pre>

== Normal Options ==
valid options for all stages (excluding preReqs)
* clearInventory : clears the inventory of the player
* giveItems: give the player the specified items.  needs a list under items: [[Valid Enchants|https://github.com/alkarinv/BattleArena/wiki/Item-Enchant-List]]
* teleportWaitroom : teleports a player into a waitroom
* teleportIn : teleports a player into the arena
* teleportOut : Teleport a player out of the arena
* teleportTo=&lt;world,x,y,z> : teleport players to the given location (This is placed underneath options)
* noTeleport : Prevent users from teleporting
* noWorldChange : Prevent users from teleporting across worlds
* health=&lt;health amount> : set the health of the player (20 is max)
* healthp=&lt;health percentage> : set the percentage health of a player (100 is max)
* hunger=&lt;hunger amount> : set the hunger of the player (20 is max)
* money=&lt;money to give> : give the player money
* experience=&lt;exp to give> : give the player experience
* pvpOn : set PvP damage to be on (overrides most other plugins). Friendly fire is off
* pvpOff : set PvP damage to be off (overrides most other plugins). No damage between players permitted
* invincible : make players invincible
* invulnerable=&lt;time in seconds> : make player invulnerable for the given seconds
* blockBreakOff : Turn off block breaking
* blockBreakOn : turn on block breaking (overrides most other plugins)
* blockPlaceOff : Turn off placing blocks
* blockPlaceOn : Turn on placing blocks (overrides most other plugins)
* dropItemOff : Disallow player to drop items
* disguiseAll=&lt;name>: disguise all players with the given value
* undisguise: undisguise players
* enchants: needs a list of potion effects under enchants. [[Potion Effect List|https://github.com/alkarinv/BattleArena/wiki/Potion-Effect-List]]
* deEnchant: get rid of all potion effects on player.  If you have Heroes it will also remove heroes effects.
* gameMode=&lt;GameMode> : Set the gamemode of the player, [adventure, creative, normal]
* doCommands : do the specified commands as the console or player.  Needs a list underneath called commands:
* storeExperience/restoreExperience: store/restore Experience 
* storeItems/restoreItems : store/restore 
* storeAll/restoreAll : store/restore experience, items, health, hunger, magic, gamemode

== onDeath Options ==
valid options for onDeath.  You can also use any of the Normal options, but the following are special to onDeath only(or just very useful).
* clearInventory : clears the item drops
* respawn: respawn the player (This options should only be used in onDeath:)
* randomRespawn: respawn the player at a random spawn location (This options should only be used in onDeath:)
* keepInventory: When players die they respawn with their same inventory (also will not drop items on death)

== onSpawn Options ==
valid options for onSpawn.  You can also use any of the Normal options, but the following are special to 
* respawnWithClass: respawn the player with whatever class they selected before death (if any)