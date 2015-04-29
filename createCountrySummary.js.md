#What is it?
This is very similar to the createWorldSummary.js except that it looks at the States/Provinces within a country. The script also shows media tweets collected for every state/province within a country. 

#How does it work?
The root level of the object contains the Country counts of:

1. All tweets in the DB (total)
2. Tweets by Point (point)
3. Tweets by Place (place)
4. Tweets by media (media)

Then, for each State/Province it nests an object key'd by the State/Province name that contains counts of:

1. All tweets in the DB (total)
2. Tweets by Point (point)
3. Tweets by Place (place)
4. RGB heat mapping for the current country compared to the rest (heat)
5. Tweets by media (media) 

This information is saved into the **summary** collection in the DB.

#What does it look like?
    {
    	"_id" : ObjectId("551cc29546b30ddd2ca40708"),
    	"name" : "Country",
    	"total" : 274,
    	"places" : 163,
    	"points" : 111,
    	"State/Province Name" : {
    		"total" : 67,
    		"places" : 0,
    		"media" : 23,
    		"points" : 67,
    		"percent" : 0.24452554744525548,
    		"heat" : "rgb(0,207,48)"
    	}
            .
            .
            .
    }

