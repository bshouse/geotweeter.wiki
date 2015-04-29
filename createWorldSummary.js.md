#What is it?
This script reduces the data in the database (see loadTweets.js) into a high level summary by Country. 
The script also gives high level summary of media tweets by Country. 

#How does it work?
The root level of the object contains the World counts of:

1. All tweets in the DB (total)
2. Tweets by Point (point)
3. Tweets by Place (place)
4. Tweets by Media (media)

Then, for each country it nests an object key'd by the country name that contains counts of:

1. All tweets in the DB (total)
2. Tweets by Point (point)
3. Tweets by Place (place)
4. RGB heat mapping for the current country compared to the rest (heat)
5. Tweets by Media (media) 

This information is saved to the **summary** collection in the DB.

#What does it look like?
    {
    	"_id" : ObjectId("551cc29446b30ddd2ca40707"),
    	"name" : "World",
    	"total" : 5439555,
     	"places" : 1127950,
    	"points" : 4311605,
    	"Country Name" : {
     		"total" : 274,
    		"places" : 163,
     		"media" : 157,
    		"points" : 111,
    		"percent" : 0.00005037176754348471,
    		"heat" : "rgb(0,0,255)"
    	}
        .
        .
        .
    }

