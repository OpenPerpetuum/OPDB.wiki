# Description

This table contains definitions for the loot drops from artifacts.

# Table Structure

|ID|Type|Name|Description|Properties|Links|
|--|----|----|-----------|----------|-----|
|1|Number|id|The ID of the artifact loot table entry.|PRIMARY||
|2|Number|artifacttype|The type of artifact.|||
|3|Number|definition|???|||
|4|Number|minquality|???|||
|5|Number|maxquality|???|||
|6|Number|chance|The probability of said item to drop.|FOREIGN||
|7|Boolean|packed|???|||

# Notes

## artifacttype

Definitely an enumerator.

## definition

Could be referring to a specific artifact definition. After all, artifacts drop different loot and this is a combined loot table.

## minquality & maxquality

??

## chance

The probability of said loot table entry to trigger. It is a number between 1 and 0.

# See Also

* [artifacts](https://github.com/OpenPerpetuum/OPDB/wiki/artifacts)