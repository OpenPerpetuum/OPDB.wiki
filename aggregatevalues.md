# Description

???  
Looks like a cache of some sort for aggregated values.

# Table Structure

|ID|Type|Name|Description|Properties|Links|
|--|----|----|-----------|----------|-----|
|1|Number|id|The index of the row in this table.|PRIMARY||
|2|Number|definition|The item definition this entry describes.||[entitydefaults.definition](entitydefaults)|
|3|Number|field|???|???|???|
|4|Object/Number|The aggregated (ie. averaged) value of said field.|FOREIGN|???|

# Notes

## definition

Seems to be an enumerator.

## field

Seems to be an enumerator.