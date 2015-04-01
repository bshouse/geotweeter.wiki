#What is it?
This is very similar to the createWorldSummary.js except that it looks at the States/Provinces within a country. 

#How does it work?
The root level of the object contains the Country counts of:

1. All tweets in the DB (total)
2. Tweets by Point (point)
3. Tweets by Place (place)

Then, for each State/Province it nests an object key'd by the State/Province name that contains counts of:

1. All tweets in the DB (total)
2. Tweets by Point (point)
3. Tweets by Place (place)
4. RGB heat mapping for the current country compared to the rest (heat)

This information is saved into the **summary** collection in the DB.

#What does it look like?
Reloading my DB with fresh data. I will update...

