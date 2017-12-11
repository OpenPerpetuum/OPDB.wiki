# Description

A unique identifier for entities. Not much is known about the nature of entities, but based on the data stored, they could be both items stored in a player's inventory or be an item out on the field/in a container.

// todo.

# Table Structure

|ID|Type|Name|Description|Properties|Links|
|--|----|----|-----------|----------|-----|
|1|Number|eid|An unique identifier for this particular entity.|PRIMARY|???|
|2|Number|defintion|The ID of the type of item.||[entitydefaults.definition](https://github.com/OpenPerpetuum/OPDB-docs/wiki/entitiedefaults)|
|3|Number|owner|The owner of the entity.||[characters.characterID](https://github.com/OpenPerpetuum/OPDB-docs/wiki/characters) ???|
|4|Number|parent|The `eid` (unique identifier) of the item that this item is a child of.||entities.eid|
|5|???|health|The current health of the entity. ???|FOREIGN||
|6|String|ename|The custom name for this entity, player-given.|||
|7|Number|quantity|How many duplicates of this item exists in this stack/definition?|||
|8|Boolean|Repackaged|Is the item repackaged for selling?|||
|9|String|dynprop|???|||

# Notes

## What's an Entity?

Errr... we don't know.

## quantity

Think of it as the stackables in Minecraft. How many Iron Ingots do you have in that one slot?

## dynprop

Could be additional properties about the items stored in a non-serialized format.  
For example, bots would have fittings, resources would be the rarity, etc.