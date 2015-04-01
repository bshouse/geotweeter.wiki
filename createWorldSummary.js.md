#What is it?
This script reduces the data in the database (see loadTweets.js) into a high level summary by Country. 

#How does it work?
The root level of the object contains the World counts of:

1. All tweets in the DB (total)
2. Tweets by Point (point)
3. Tweets by Place (place)

Then, for each country it nests an object key'd by the country name that contains counts of:

1. All tweets in the DB (total)
2. Tweets by Point (point)
3. Tweets by Place (place)
4. RGB heat mapping for the current country compared to the rest (heat)

This information is saved to the **summary** collection in the DB.

#What does it look like?
Reloading my DB with fresh data. I will update...

