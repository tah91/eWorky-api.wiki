# General

There are three kind of output format available : json, jsonp and xml

* to get jsonp, put the extra param **jsoncallback=?** add the end of your query
* to get json, put the extra param **json=?** add the end of your query (not needed if the ContentType of http header is "application/json")
* to get xml, no extra param as it is the default  format

The parameters used in the query can be array of int (for exemple the [[types]] parameter of search action), in this case the array elements should be comma separated (e.g. [1,5])

Today, the localization is not implemented yet, meaning that all output strings will be in french (type of working place, amenities etc...)

# Types

Here are the enumeration used for the parameters :

* [[types]]
* [[features]]
* [[orderBy]]
* [[offerType]]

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

**Note that you must give either a _place_ or a _name_ or a couple of coordinates _latitude/longitude_ near where you want to search a place**

* **place** _string_ :  the place near where you want places (e.g. : Paris or 91940 or anything else)
* **name** _string_ :  the name of your place (e.g. : Starbuck)
* **latitude** _double_ :  the latitude of the place near where you want places (e.g. : 48.3745443)
* **longitude** _double_ :  the longitude of the place near where you want places (e.g. : 2.866743)
* **boundary** _double_ :  the search will be into a circle with this boundary radius (in kilometers), default value is 50
* **offerType** _int_ : the kind of [[offerType]] you are looking for, default value is -1
* **orderBy** _int_ :  how the result is sorted ([[orderBy]]), default value is 1
* **types** _array of int_ : filter the [[types]] of places. if empty, all kind of places will be searched. (ex : [1,5] will only look for _Cafe / Restaurant_ and _Hotel_ )
* **features** _array of int_ : filter the [[features]] of places. if empty, places with any features will be searched. (ex : [0,1] will only look for places with _wifi_ and _coffee_)
* **maxCount** _int_ : the max number of places that are fetched, default value is 30.

_Return type :_

an array of [[localisation]]

## Details

_To get a specific[[localisation]], given its id_

_example of url :_

http://www.eworky.com/api/localisation/details?id=2&json=1

_HTTP Method :_

GET

_Parameters :_

* **id** _int_ :  the if of the place you are looking for (e.g. : 2)

_Return type :_

an [[localisation]]

## Connect

_To get connected_

_example of url :_

http://www.eworky.com/api/localisation/connect&json=1

_HTTP Method :_

POST

_Parameters :_

* **login** _string_ :  your login (e.g. : login@example.com)
* **password** _string_ :  your password (e.g. : pwd)

_Return type :_

an [[auth]] response, giving data about the user, especially his token
