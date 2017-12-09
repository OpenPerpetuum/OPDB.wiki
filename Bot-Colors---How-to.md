All bot 'instances' (entities) can be given several dynamicproperties:
```
dbo.entities  
[eid] = uniq id  
[owner] = id of char  
[definition] = id of entityDefault (class)  
...etc..  
[dynprop]=#armor=t0000803F#currentcore=t0000803F#tint=cff.ff.ff.ff  
```
#decay = Paint "damage"(1byte=0xff full paint 0x00=stripped)  
#armor = TODO seems to be repair state - possibly armor hp dmg on field
#currentcore = TODO current accum? ???  
#tint = color value RGBA (Alpha works more like value, does not go transparent)  
