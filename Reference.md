# General

The parameter used in the query can be array of int (for exemple the **types** parameter of search action), in this case the array elements should be comma separated (e.g. [1,5])

# Types

### Mapping for the _type_ parameter :

* 0 : Spot Wifi
* 1 : Café / Restaurant
* 2 : Bibliothèque / Musée
* 3 : Espace public numérique / Cybercafé
* 4 : Espace voyageurs
* 5 : Hôtel
* 6 : Télécentre
* 7 : Centre d'affaires
* 8 : Espace de coworking
* 9 : Hôtel d'entreprises
* 10 : Lieu privé

### Mapping for the _feature_ parameter:

* 0 : Wifi
* 1 : Coffee
* 2 : Resto
* 3 : Parking
* 4 : Handicap

### Localisation :

* **id** _int_ : internal id of the place
* **name** _string_ : name of the place
* **latitude** _double_ : latitude of the place
* **longitude** _double_ : longitude of the place
* **description** _string_ : a short description of the place
* **image** _string_ : an url of an image of the place
* **address** _string_ : address of the place
* **city** _string_ : city of the place
* **type** _string_ : type of the place, see what it can be
* **url** _string_ : the eworky url of the place
* **rating** _string_ : the average rating by eworky members
* **comments** _array of comment_ : list of comment given by eworky members
* **fans** _array of member_ : list of eworky member who like this place

### Comment :

* **id** _int_ : internal id of the comment
* **date** _string_ : name of the place
* **author** _member_ : object containing description of the post author
* **post** _string_ : content of the post
* **rating** _int_ : user rating of the overall quality of a place
* **ratingPrice** _int_ : user rating about the price in the place
* **ratingWifi** _int_ : user rating about the wifi quality in the place
* **ratingDispo** _int_ : user rating about the availability in the place
* **ratingWelcome** _int_ : user rating about the reception in the place

### Member :

* **id** _int_ : internal id of the member
* **firstName** _string_ : first name of the member
* **lastName** _string_ : last name of the member
* **avatar** _string_ : url of the avatar of the member
* **companyName** _string_ : company name of the member
* **city** _string_ : city of the member
* **profile** _string_ : profile of the member it can be : 
* **description** _string_ : a short description of the member
* **twitter** _string_ : twitter url of the member
* **facebook** _string_ : facebook url of the member
* **linkedin** _string_ : linkedin url of the member
* **viadeo** _string_ : viadeo url of the member

# Actions

## Search

_example of url :_
http://www.eworky.com/api/localisation/search

_HTTP Method : _
GET

_Parameters :_

* **place** _string_ (required) :  the place near where you want places (e.g. : Paris or 91940 or anything else)
* **types** _array of int_ : filter the type of places. if empty, all kind of places will be searched. (ex : [1,5] will only look for _Café / Restaurant_ and _Hôtel_ )
* **features** _array of int_ : filter the features of places. if empty, places with any features will be searched. (ex : [0,1] will only look for places with _wifi_ and _coffee_)
* **maxCount** _int_ : the max number of places that are fetched, default value is 30.

_Return type :_

an array of [[ _localisation_ ]]




