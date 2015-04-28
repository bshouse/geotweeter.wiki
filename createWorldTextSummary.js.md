# Smiley Face Analysis

***
# What is it?
This script reduces the data in the database (see loadTweets.js) into a high level summary by Country. Providing the percentage of tweets that contain smiley faces for each country. 

# How does it work?
The root level of the object contains the World counts of:

1. Name of the Summary

Then, for each country it nests an object key'd by the country name that contains counts of:

1. All tweets by the country
2. Number of tweets by the country which contain a smiley face
3. Corresponding percentage (smiley tweets/total tweets)
4. RGB heat mapping for the current country compared to the rest (heat)

This information is saved to the **summary** collection in the DB.

# What does it look like?
```
{
	"_id" : ObjectId("553a96cfc814d8d2bfbd19cc"),
	"name" : "World Text",
	"Country Name" : {
		"total" : 3000,
		"textMatch" : 300,
		"percent" : 0.10,
		"heat" : "rgb(231,225,239)"
	}
        .
        .
        .
}
```
