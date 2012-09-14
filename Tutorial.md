Before being able to use any of the "Match Types" or "Events" they will need to be run in an "Arena"

An **Arena** at it's most basic is just one spawn point, though usually you will want two or more spawn points.

## Super basic setup
1. Stand at the location where you want the arena to be, first spawn location
2. **/arena create myArena** (creates the arena "myArena" and sets 1st spawn).
3. Stand at the location you want the second spawn to be
4. **/arena alter myArena 2** (creates the second spawn)
5. Give your players the correct permission to join an arena. permission is **arena.arena.join**
6. type **/arena join**
7. have some one else type **/arena join**

## Creating Arenas
**/arena create \<arena name> [team size] [# teams]**

Examples
* /arena create myArena
* /arena create myArena 1+ 2+

This will create an arena called "myArena" that has a spawn location where you are standing. To use this arena you will need two or more teams(or players if they are alone), and teams can be of size 1(solo) +(any size of team). If you wanted to make teams of 5 enter as a solo group(like a group entering a dungeon), you would do.

/arena create myDungeon 5 1 : so this only allows "types" or "events" where 5 players are in a team, only 1 team enters at a time.


## Altering Arenas
### Adding a new spawn
**/arena alter \<arena name> \<spawn #>**

Examples:
* /arena alter myArena 2 : This will add a second spawn location to myArena where you are standing
* /arena alter myArena 1 : This will change the first spawn to where you are standing

### Change the Type
**/arena alter \<arena name> type \<type name>**

If you want to change the arena from one type to another, like deathmatch to arena.

Examples:
*/arena alter myArena type deathmatch

### Add a wait room spawn location
**/arena alter \<arena name> waitroom \<wait spawn #>**


## Return to [[Home]] page
