![ArchitecturalOverview](https://github.com/pskenny/pargon-podcast/blob/master/Resources/Architectural%20Overview.png)
# Architectural Overview
***
This application will act as a manager and player for the users podcast library.  
* It will allow the user to download or stream the podcasts via a RSS feed.
* It will allow the user to store and categorize their podcasts. information on these podcasts will be stored in a local database.
## Main Components
### User Interface
* a list of the users podcasts which can be organised by custom categories and favorites
* an option to add a new podcast via RSS Url
* an option to search for new podcasts through the application
* a media player that will play the podcasts. (play,pause,next,previous buttons ect..)
### DataBase
* the database will be local to the users machine.
* the database will store Rss urls for the users podcasts and where they are stored on the local machine if downloaded.
* the database will store episode information such as which episodes the user has watched
* the database will store information about each podcast such as genre
* for more information on the database see the [Database](https://github.com/pskenny/pargon-podcast/wiki/Database-Design) section of this wiki 
### Media Player
* will allow the user to play podcasts from the local machine or stream them from the RSS feeds stored in the local database
*Play button, pause button, back and forward episode, save current position button.







 
