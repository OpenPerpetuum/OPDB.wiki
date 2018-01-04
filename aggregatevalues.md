# Description

Value of some property (aggregatefield) that is a parameter on that entity default definition.

# Table Structure

|ID|Type|Name|Description|Properties|Links|
|--|----|----|-----------|----------|-----|
|1|Number|id|The index of the row in this table.|PRIMARY||
|2|Number|definition|The item definition this entry describes.||[entitydefaults.definition](entitydefaults)|
|3|Number|field|the property that this value modifies on the entity def|???|[aggreatefield](aggregatefield)|
|4|Object/Number|The aggregated (ie. averaged) value of said field.|FOREIGN|???|

# Notes

## field

Seems to be an enumerator.