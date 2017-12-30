# Description

This is an enumeration table containing the categories of news.

# Table Structure

|ID|Type|Name|Description|Properties|Links|
|--|----|----|-----------|----------|-----|
|1|Number|id|The index of the entry.|PRIMARY, UNIQUE|[news.type](news)|
|2|String|category|The name of the category.|UNIQUE||
|3|Object|news|A list of news articles that are within this category.|FOREIGN|[news](news)|

# See Also

* [news](news)
* [decorcategories](decorcategories)
* [storecategories](storecategories)
* [effectcategories](effectcategories)
* [extensioncategories](extensioncategories)
* [attributeFlags](attributeFlags)
* [categoryFlags](categoryFlags)
* [slotFlags](slotFlags)