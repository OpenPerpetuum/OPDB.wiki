# Description

This is a description of the table.

# Table Structure

|ID|Type|Name|Description|Properties|Links|
|--|----|----|-----------|----------|-----|
|1|Number|id|The index of the entry in this table; row number.|PRIMARY, UNIQUE||
|2|Number|zoneid|The Zone ID that this entry is referring to.||[zones.id](https://github.com/OpenPerpetuum/OPDB/wiki/mineralconfigs)|
|3|Number|materialtype|The Material ID that this entry is referring to.||[materials.id](/materialtype)|
|4|Number|maxnodes|How many active lumps of this material can be active at once?
|5|Number|maxtilespernode|What is the maximum amount of tiles in each lump can contain ore?|||
|6|Number|totalamountpernode|Overall, within a lump, how much material is available?|||
|7|Number|minthreshold|The percentage of the maximum amount that is the minimum threshold of available materials. ???
 Despawn threshold ???|FOREIGN||

# See Also

* [materials](/materialtype)