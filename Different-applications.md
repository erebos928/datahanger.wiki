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
To see the result open recipe01.html
## 2) Displaying female and male symbols instead of words:
This is a specific case of using the derivations of a field value i.e. the result of application of a function on it. For this, we should add a function on the field's entry in the map:
{"field":"gender","node":"//*[@id='gender']","operation":"INSERT","fn":genderDisplay},
This says that apply the genderDisplay function on the field's value before inserting on the node.
definition of genderDisplay function can be as follow:
<pre>
function genderDisplay(key,value,item,targetNode,contextNode,namespace){
  if (value === "Male")
    return "&lt;i class='fa fa-mars' style='font-size:24px;color:red'></i>";
  else
    return "&lt;i class='fa fa-venus' style='font-size:24px;color:purple'></i>";
}
</pre>
to see the result you can open the recipe02.html file.