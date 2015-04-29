#What does it do
This script takes a file or folder as input and distills the tweet into a simple JSON object to be used for creating summaries and exploring the data by geographic regions.

#How does it work
The input file(s) must be a simple JSON.stringify() object that represents a single tweet per line. If a folder is specified, it will attempt to process all files in the folder and **delete them** when it is done. The converted tweets are then stored in the database (configurable in the package.json) in the **twitter** collection.

#What does the output look like
    {
    	"_id" : ObjectId("551c2ee0075dcf57286ae8f4"),
    	"type" : "Feature", 
    	"geometry" : {
    		"type" : "Point",
    		"coordinates" : [
    			-48.656855,
    			-26.998482
    		]
    	},
    	"properties" : {
    		"point" : true,
    		"id" : "##################657",
    		"text" : "Yo, I'm on twitter. Tweet me up.",
    		"user_id" : "AB###234234",
    		"screen_name" : "TwitterUser",
                "media" : "either picture or video link",
    		"country" : "TweetCountry",
    		"state" : "StateOrProvince",
    		"timezone" : "LocalTimeZone",
    		"local_timestamp" : "Thu Mar 19 21:15:05 -0300 2015",
    		"local_hour" : "21",
    		"local_doy" : "78",
    		"local_dow" : "Thursday"
    	}
    }

The first part of the object is the GeoJSON data. The **properties** object contains the tweet and derived data.
* properties.point is true when the tweet had coordinates and false when identified as a place (usually a GeoJSON polygon)
* properties.id is the twitter id_str
* properties.text is the twitter text
* properties.user_id is the twitter user id
* properties.screen_name is the twitter user's screen name
* properties.media is the media collection (image or video) in the tweet
* properties.country is the country identified based on the geo tag
* properties.state is the state/province identified based on the geo tag
* properties.timezone is the timezone the tweet was sent from based on the geo tag
* properties.local_timestamp is the timestamp in the timezone based on the geo tag
* properties.local_hour is the local hour of the day that the tweet was sent
* properties.local_dow is the local day of the week (Monday, Tuesday, etc) that the tweet was sent
* properties.local_doy is the day of the year the tweet was send (1 - 365)




