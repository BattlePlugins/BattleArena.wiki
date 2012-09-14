# Events

Tournaments can be started on any event type. Such as FreeforAlls and DeathMatches **ffa,dm**. Or if you have them downloaded, Paintball events and Spleef events **epb, espleef**(can be found on bukkit)

## Auto run an event: The simplest way to make an event happen
If you want the event to start after a fixed amount of time. Do it automatically, it will announce instructions every minute until it starts.

**/\<event> auto**

Example: **/ffa auto**

## Opening an event
If you want to open an event, but leave it open until you want to start. then use
**/\<event> open**

Example: **/ffa open**

## Starting an event
This should be run after you open an event.  Or if you want to make the auto event start immediately
**/\<event> start**

## Cancelling a tournament
**/\<event> cancel**

## Declaring a winner of a match
This is not a tournament option, but it's useful sometimes if something unexpected occurs
**/arena winner <player name>**

## Full commands, with all options
Valid Options:
* Rated, Unrated
* teamSize=<range>: Example teamSize=1+ ( 1 or more players per team ): Example teamSize=2 (2 players per team)
* nTeams=<range>: Example nTeams=2 (2 teams competing), Example nTeams=2+ (2 or more teams, useful for tournaments)
* silent : Dont announce event messages
* time=<# seconds> : Example time=60, seconds till event starts (only used for **auto**)
* interval=<# seconds>: How often to announce this event is starting messages (only used for **auto**)
* arena=<arena>: Specify a specific arena to run this event in.
**/\<event> auto [rated or unrated] \<team size> \<# of teams> [amount of time before start (in minutes)]**

Example: **/ffa auto teamSize=1 nTeams=2+** will run a free for all
Example: **/ffa auto teamSize=2 nTeams=2+** will run a 2 team free for all.
Example: **/ffa auto teamSize=1+ nTeams=2** will run a competition between 2 teams. Last team with players alive wins.






