Different recipes:
## 1) Display data in Html table: This requires a proper html table structure. Steps are as follows:
1. Determining which field of the data will go on which Html node. For example, the field first_name will be inserted on the node with id fname so we have this entry in the map: "field":"first_name", "node":"//*[@id='fname']", "operation":"INSERT". This way we prepare the map.
2. Considering the context. Context is the pattern that repeats. We need the XPath address of this element. For example, "//*[@id='branch']" which points to a Html element with id equal to 'branch'.
3. Add script references in the Html. The required javascript files are:
* core.js
* cracker.js
* datahanger.js
4. A starter javascript file to be referenced in the Html. For example, recipe01.js. In this file we define a starter function that fires the data filling using the data, context , map and optionally a namespace.
like this: fire(data,"//*[@id='branch']",map01,"department.user");
5. Calling the starter function either when the page is loaded or on lunching an event for example on clicking a button.