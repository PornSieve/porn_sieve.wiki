### Overview of the code ###

The GUI is located in main.py as well as some other functions for interacting with the rest of the code through that GUI.

The user experience is as follows: the user tells the program to scrape a given subcategory and sub-pages of a pornographic video site. Preview images are then displayed to the user, along with some meta-data and the ability to open up the currently displayed video in a browser. The user is asked to give feedback on how much they like the video, and then another video is displayed to them. Over time, the program gets better and better at predicting which videos the user will like.

From a programming perspective, we can break the code into 5 broad categories:
1. There's the interface between the user and the code, located primarily in main.py.
2. There's the scraper which handles gathering the requested data from the website.
3. There's the database code that consists primarily of function names for SQLite commands that saves video metadata and a user's opinion about a given video (if such information has been provided).
4. There's the class which handles trying to figure out how much a user is going to like a video.
5. Finally there's the "populateQ" function which coordinates all of the above to produce add videos to a priority queue ordered by the the likelihood a user will like a video.

## The UI ##
TkInter is ugly as sin, so I use the PySide Python wrapper for the Qt graphics framework. Creation of the UI is located in main.py and divided into three columns and split into init_left_pane, init_middle_pane and init_right_pane. It's mostly very uninteresting, but there are a few functions which actually do something worth talking about.

First we have pop_video. This handles getting a video out of the queue, saving which one we were on last time (in case we accidentally pressed skip one too many times). unpop_video swaps out the current video from the last video.

refresh_images actually does more than just refresh the images at this point. It resets the entire screen to display information about the current video under consideration.

Otherwise, the non-ui elements of Window consists largely of holding variables as the user sets them, calling other functions when the user says to, and, you know, just generally being a graphical user interface.

## The Database ##
The SQLite database that keeps track of the videos and ratings is called default.db and the Database class that consists mostly of SQLite commands. I tried as much as I could to do any formatting into and out of the database inside this class so that the API only requires you know what it does and not how it does it. That is, you save a dictionary of site data and any formatting of that data dictionary required to save it should go inside the method call.

## The Predictor ##

The basic process is as follows:
1. Convert a list of tags into an array of numbers.
2. Perform reduce highly-correlated and repetitive tags into a much smaller set of 200 features.
3. Add additional non-tag information like the duration of the video, the number of views, and the average rating are also appended to the end of the vector.
4. Use a Random Forest Regressor to predict the user's feedback on that video.

We use a RandomForestRegressor to make predictions about what a user will like. Because this isn't the most performant algorithm, and having stressed too much trying to alter sklearn RandomForest code to create an online RandomForest, basically what we do is initially fit the Forest with a random selection of 250 videos. Then, in the background without the user ever having to think about it, we train the full random forest in a background thread and when we're done quietly replace the old predictino model with the new one.

Additionally, to keep from fitting the model every time the user starts up, we load a saved model if it's available.

The predictor also has two additional components: the encoder and a Principal Component Analysis object. The encoder handles turning a list of tags into a vector of mostly 0s and a few 1s. Each tag, then, has it's own position in the input vector, and whether or not a video has that particular tag is give by a zero or one. Technically, if a tag is repeated (which can also occur if a word appears not just in the list of tags, but the title since the title is broken up and added to tags as well), then that vector can have a 2 or 3 in there.

The ThreadedFit class is a Qt-Compatable thread which fits the encoder (tag -> array position), the PCA class, and the Random Forest, then saves it in the background.

## The Scraper ##

We have this broken up into two files: site_interfaces.py and scraper.py. Site interfaces grabs the data from a given site and returns it to the function requesting that information. The function requesting the information will mostly be the PopulateQ thread found in scraper.py. I tried to keep the site interfaces as flat as possible, so most of the logic for what site data to get and what to do with it is located in PopulateQ. 

PoulateQ:
1. selects the site to be used
2. asks for the next gallery url
3. requests that gallery url be scraped for videos and images
4. requests a video url be scraped for metadata
5. saves that metadata into the database
6. gets the Predictor's opinion on how good of a video this is
7. places the url into the video queue with a priority proportional to the predicted user feedback

As of the moment I'm writing this, only one site is officially supported, but other sites are planned. So if you're reading this at a time when only xvideos is supported, ignore the fact that there's only one and I'm using a lot of plurals.

As for the site selectors, I have the primary Scraper class which tries to encapsulate the information and procedures needed to scrape a website that are common to all websites in question. Then for every site we want to scrape, we need to subclass Scraper and include the logic and information specific to that particular site. Even then, xpath information is stored separately in csv files inside a folder for each specific site.