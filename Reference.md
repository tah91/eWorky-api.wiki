# General

The parameter used in the query can be array of int (for exemple the **type** parameter of search action), in this case the array elements should be comma separated (e.g. [1,5])

Mapping for type :

* 0 : SpotWifi
* 1 : SpotWifi
* 2 : SpotWifi
* 3 : SpotWifi
* 4 : SpotWifi
* 5 : SpotWifi
* 6 : SpotWifi

# Search

http://www.eworky.com/api/localisation/search

HTTP Method : GET

Parameters :

* **place** _string_ (required) :  the place near where you want places (e.g. : Paris or 91940 or anything else)
* **type** _array of int_ : filter the type of places. if empty, all kind of places will be searched, the int are comma separated. (ex : [1,5] will look for and )
