#Requirements
* React
* MongoDB
* Node
 * Dependencies
    ```
    bson
    line-reader
    moment-timezone
    mongodb
    turf
    classnames
    ````

 * Peer Dependencies
    ```
    react
    ```

 * Development Dependencies
    ```
    browser-sync
    css-loader
    extract-text-webpack-plugin
    gulp
    gulp-util
    jest-cli
    jsx-loader
    lodash
    react
    react-tools
    style-loader
    webpack
    ````

* Ruby
    ```
    sinatra
    thin
    mongo
    bson_ext
    json
    ```
* Java (Optional for Tweet Collection)

#Installation
1. Download/Clone GeoTweeter
2. In the GeoTweeter directory run: npm install
3. In the GeoTweeter directory run: bundler install
4. Edit the package.json and make sure:
 * config.db_url is set properly for your MongoDB setup
 * webserver ip/port are correct

#Collection Tweets
(Note: This is optional and can be skipped if you already have GeoTagged Tweets)

1. Move into bin/Geo/TwitterGeoSampler
2. Run: java -jar TwitterGeoSampler.jar searchTerm1 searchTerm2 searchTermX

This will collect 10,000 Geo Tweets that fit your search and exit. Want something else? Check out the [TwitterGeoSampler](https://github.com/bshouse/twitter-geo-sampler) repository.


#Running
(Note: MongoDB must be running for all the following sections)

i.e. ```$ mongod --dbpath [path to db] --nojournal``` for development

##Loading Data

1. Move into bin/
2. Run: node loadTweets.js [file OR /path/to/directory/]

(Note: The files must be stringified JSON with one tweet per line)

##Create Indexes

1. Move into bin/
2. Run: node createIndexes.js

##Generate High level Summary

1. Move into bin/
2. Run: node createWorldSummary.js
3. Run: node createCountrySummary.js
4. Run: node createWorldDaySummary.js
5. Run: node createWorldHourSummary.js
6. Run: node createUserSummary.js
7. Run: node createWorldTextSummary.js
8. Run: node createWorldTravelSummary.js

##Run the webserver
1. Move into the GeoTweeter root directory
2a. Run Production: ruby geoapp.rb
2b. Run Test: npm start


##Browsing the Website
1. Open your web browser
2. Navigate to: 
 * Production- http://localhost:3000
 * Test- http://localhost:3001


