There are many different **"match types"** by default they are the following, but by changing the config you can make any match type any other, or change them to make your own.

## Match Types:
* Arena: You fight with what is given to you in the config. You can't bring items in or out.
* Skirmish: You bring in what you want to fight with, you take out whatever you pick up.
* Battleground: 1 minute match where the winner is the one with the highest kills after 1 minute.  4 teams of 1 player each compete.
* Colliseum: 4 teams against each other, last man standing wins.

## Creating an arena for another match type
1. Choose which match type you are making an arena for. You can choose **arena, skirmish, bg(battleground), col(colisseum)**  In this tutorial we will use the command bg, to make a new battleground match arena.  By default a battleground match has 4 people fighting it out, so we should add at least 4 spawns.
2. Stand at the location where you want the arena to be, first spawn location
3. **/bg create myBGArena** (creates the arena "myBGArena" for a battleground match and sets 1st spawn).
4. Stand at the location you want the second spawn to be
5. **/bg alter myBGArena 2** (creates the second spawn for "myBGArena")
6. **/bg alter myBGArena 3** (creates the third spawn for "myBGArena")
7. **/bg alter myBGArena 4** (creates the fourth spawn for "myBGArena")
8. Give your players the correct permission to join an arena. permission is **arena.bg.join**
9. type **/bg join**
10. have three other people type **/bg join**

After this all players will be transported in where the person with the most kills at the end of 1 minute wins.

## Return to [[Home]] page