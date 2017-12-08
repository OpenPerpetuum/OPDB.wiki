## Entities
Entities are any instance of a class of objects in game, any item stored anywhere, including all storage nodes, are here.  
Fields:  
[eid] << 'unique' random ID (use SP: dbo.getRandomEid() )  
[definition] <<definition id from EntityDefault  
[owner] <<Character ID  
[parent] << storage node (will be another entity)  
[health] << repair condition  
[ename] << player-generated name of object  
[quantity] << stack quantity  
[repackaged] << " "  
[dynprop] << TODO some dynamic property, likely unique behavior based on type of item, depends on server-side dict/logic  

## EntityDefaults  
These are the  "Definitions" of entities, the template or specification of the objects that are instances of these types.    
[definition] << Definition ID  
[definitionname] << name  
[quantity] << TODO why does this have quantity?  
[attributeflags] << TODO ??  
[categoryflags] << TODO ??  
[options] << **THIS is where all of the object attributes are, as a specific dictionary** GenXYString  
[note] << just notes, sometimes Hungarian  
[enabled] << Flag to enable item (TODO ??)  
[volume] << cargo volume  
[mass] << mass of object (TODO is different/side effect with default_mass of bot?)  
[hidden] << Flag to hide item  
[health] << TODO not clear why health is also here  
[descriptiontoken] << token for I18n L10n -- TODO need access to edit this or override with client-side file  
[purchasable] << TODO flag for market? -- confirm with market service tables  
[tiertype] << From TierType Enum {Undefined,Normal,Prototype,Special}  
[tierlevel] << Tech level  