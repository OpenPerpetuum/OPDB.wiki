# Description

This table contains a list of prop ("static" or "cosmetic" world objects) categories.

# Table Structure

|ID|Type|Name|Description|Properties|Links|
|--|----|----|-----------|----------|-----|
|1|Number|id|The ID of the category entry.|PRIMARY, UNIQUE||
|2|String|categoryname|The name of the category.|UNIQUE||
|3|Object|decor|A list of decor on the field that fit this category.|QUERY/EXTERNAL|[decor](https://github.com/OpenPerpetuum/OPDB/wiki/decor)|

# Notes

# See Also

* [decor](https://github.com/OpenPerpetuum/OPDB/wiki/decor)