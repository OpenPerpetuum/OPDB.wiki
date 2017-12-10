Modules seem to be (mostly) a combination of Aggregate Fields, values and modifiers.  

The AggregateField specifies the "field" or property to be modified.    
The AggregateValue specifies for the "definition" (module id from entitiesdefaults) the "field" (property) and Value (the actual value of that property in real numbers!)  

AggregateModifiers?? TODO dont know what this is doing  
 
[perpetuumsa].[dbo].[aggregatevalues]  
[id] - index  
[definition] - id from entityDefault  
[field] - id to [aggregatefields]  
[value] - real number of property (TODO unless modified by aggModifiers?!)  

