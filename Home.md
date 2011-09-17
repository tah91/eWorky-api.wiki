This page provide documentation for people who want to use eWorky api

# What is eWorky ?

eWorky is a Website which gathers information about workplaces all around the world.

Using eWorky.com will enable you to quickly find the perfect spot to work that will match all your expectations. You will know its precise location, what pieces of furniture, facilities (meeting room, offices, professional workplaces…) or electronic devices (beamer, free Wifi, catering service…) are available. On top of that, it will soon be possible to book spaces online on eWorky.com.

EWorky is also a community, where people can share their tips and tricks about the workplaces they know and discover some others.

# The api 

eWorky  API allows developers to access eWorky core functionalities :  you can search for a workingplace given an address, or coordinates,you can filter by type (wifi spot, buisness loung etc...), by available features (wifi, cafe etc), by location type (coworking place, library etc). It will give you a list of places  with the details (description, rating, image, amenities…) , the comments on each place, the eworky fans of each place. It also provide a way of fetching member details (their favorite places, description, avatar, twitter, etc)

# Reference

You can find the list of all actions availables, with their parameters, and a description of  the output in the [[reference]] page.

# Getting started

For the moment, only get calls are implemented for the api. The response will look like this for json output:

<pre>
{
  "meta": {
    "statusCode": 200,
    "message": "SUCCESS"
  },
  "response": …
}
</pre>

and for xml output :

    <OutputOfListOfLocalisationJson xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
      <meta>
        <statusCode>200</statusCode>
        <message>SUCCESS</message>
      </meta>
      <response>
      ...
      </response>
    </OutputOfListOfLocalisationJson>

Meta will tell you if the request has succeded, in this case all the data will be in response. Look at the reference to see what it can be.

[Here](https://github.com/tah91/eWorky-api) are two small samples (html + android) to see what you can do.
