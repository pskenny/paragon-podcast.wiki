![ArchitecturalOverview](https://github.com/pskenny/pargon-podcast/blob/master/Resources/Architectural%20Overview.png)
# Architectural Overview
***

This application will act as a manager and player for the users podcast library.  
* It will allow the user to stream the podcasts via a RSS feed.
* It will allow the user to store and their podcasts. information on these podcasts will be stored in a local database.

## Main Components

### User Interface

* a list of the users podcasts
* a list of episodes for each podcast
* an option to add a new podcast via RSS URL
* a media player that will play the podcasts. (play,pause,next,previous buttons etc..)

### Database

* the database will be local to the users machine.
* the database will store RSS Metadata
* for more information on the database see the [Database](https://github.com/pskenny/pargon-podcast/wiki/Database-Design) section of this wiki 

### Media Player

* will allow the user to stream podcasts from the RSS feeds stored in the local database
* Play button, pause button, change play back speed buttons.

## Technology Stack

The technology stack consists of SQL Server Express SQLite, UWP and .Net.

[SQLite](https://www.sqlite.org/index.html) is a server-less SQL library embedded in an application. The database for podcast and podcast episode information will be stored using it.

[UWP](https://docs.microsoft.com/en-us/windows/uwp/get-started/universal-application-platform-guide), Universal Windows Platform, is a Windows platform agnostic application architecture. It will provide the user interface and only target Windows 10.

[.Net Framework](https://www.microsoft.com/net/) is Windows software framework that supports multiple programming languages and simplifies Windows development significantly. This project uses C# codebase.



 
