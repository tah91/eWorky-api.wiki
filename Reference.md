# General

There are three kind of output format available : json, jsonp and xml

* to get jsonp, put the extra param **jsoncallback=?** add the end of your query
* to get json, put the extra param **json=?** add the end of your query (not needed if the ContentType of http header is "application/json")
* to get xml, no extra param as it is the default  format

The parameters used in the query can be array of int (for exemple the [[types]] parameter of search action), in this case the array elements should be comma separated (e.g. [1,5])

# Types

Here are the enumeration used for the parameters :

* [[types]]
* [[features]]

And the object types that are returned in action response

* [[localisation]]
* [[comment]]
* [[member]]

# Actions

## Search

_To search for [[localisation]], given a place and some optional criteria_

_example of url :_

http://www.eworky.com/api/localisation/search?place=paris&features=[0,1]&json=1

_HTTP Method :_

GET

_Parameters :_

* **place** _string_ (required) :  the place near where you want places (e.g. : Paris or 91940 or anything else)
* **types** _array of int_ : filter the [[types]] of places. if empty, all kind of places will be searched. (ex : [1,5] will only look for _Cafe / Restaurant_ and _Hotel_ )
* **features** _array of int_ : filter the [[features]] of places. if empty, places with any features will be searched. (ex : [0,1] will only look for places with _wifi_ and _coffee_)
* **maxCount** _int_ : the max number of places that are fetched, default value is 30.

_Return type :_

an array of [[localisation]]




