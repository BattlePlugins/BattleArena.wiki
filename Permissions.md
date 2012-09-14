# Setting up Permissions

\<event>: a match type/event. Examples: **arena,skirmish,ffa,dm,col,bg,tourney**

## If you don't have a permissions plugin
You can use this as a starting point for your server. Copy this [permissions.yml(http://pastebin.com/DVZiERpj) into your servers permission.yml.

## Joining
perm: **arena.\<event>.join**

examples:
* **arena.arena.join**
* **arena.skirmish.join**
* **arena.col.join**
* **arena.bg.join**
* **arena.tourney.join**
* **arena.ffa.join**
* **arena.dm.join**

## Admins
Permission to create,delete, etc 

perm: **arena.admin**