# Default config
The current default [[config.yml|https://github.com/alkarinv/BattleArena/blob/master/default_files/config.yml]]

## Setting up classes
Just add another class underneath **classes:**.

items and enchant sections are both optional. 
Example
<pre>
classes:
    myNewClassName:
        items:
            - diamond_chest: 1
            - diamond_sword: sharp:2 knockback:1 1
            - bread: 3
        enchants:
            - speed:2
</pre>

## Match Stages
A match is composed of 5 different stages.

1. onOpen: For events this happens when you open the event. For matches when players get matched from the queue.
2. onPrestart: time between onOpen and onStart.
3. onStart: Match starts
4. onVictory: One player or team is victorious
5. onComplete: match finished

## Valid options
Any of these stages can have **any** of the options.
* valid options for everything but preReqs
* clearInventory,
* giveItems: needs a list under items
* teleportIn
* teleportOut
* pvpon or pvpoff
* health=<health amount>
* hunger=<hunger amount>
* money=<money to give>
* experience=<exp to give>
* teamPvpOn : if not specified defaults to off
* respawn: 
* enchants: needs a list of enchants under enchants
* deEnchant: get rid of all potion effects on player
* disguiseAll=<name>: disguise all players with the given value
* undisguise: undisguise players
* storeExperience/restoreExperience: store/restore Experience 
* storeItems/restoreItems : store/restore items


