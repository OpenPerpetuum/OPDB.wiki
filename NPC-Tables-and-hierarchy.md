Keys and relationships:  
```
dbo.npcflock.presenceid -> dbo.npcpresence.id

dbo.npcflock.definition -> dbo.EntityDefaults.definition
dbo.presence.spawnid -> dbo.zones.spawnid
```

Fields of interest:  
```
dbo.npcflock.flockmembercount -> number of Presences
dbo.npcflock.spawnoriginx/y-> spawn origin (zone coords)
dbo.npcflock.spawnrangemin/max-> radius from origin in which npcs can appear
dbo.npcflock.respawnseconds-> respawn time
dbo.presence.totalspawncount-> ??? used?
dbo.presence.homerange-> deaggro radius
dbo.presence.respawnmultiplierlow-> ???? how many killed before respawnable?
dbo.presence.iscallforhelp-> ??All 1 -- enforce gang aggro? cant pull single targets
dbo.presence.behaviorType-> orange=1, red=2 (0=orange but wont target back)
```