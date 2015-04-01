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
    		"id" : "578711319282630657",
    		"text" : "@OiDerick se tranca no quarto e fingi q ta dormindo qndo alguem chegar perto do seu quarto",
    		"user_id" : "858962084",
    		"screen_name" : "_beckermirela",
    		"country" : "Brazil",
    		"state" : "Santa Catarina",
    		"timezone" : "America/Sao_Paulo",
    		"local_timestamp" : "Thu Mar 19 21:15:05 -0300 2015",
    		"local_hour" : "21",
    		"local_doy" : "78",
    		"local_dow" : "Thursday"
    	}
    }

The first part of the object is the GeoJSON data. The **properties** object contains the tweet and derived data.
