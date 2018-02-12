![ArchitecturalOverview](https://github.com/pskenny/pargon-podcast/blob/master/Resources/Architectural%20Overview.png)
# Architectural Overview
***
This application will act as a manager and player for the users podcast library.  
* It will allow the user to download or stream the podcasts via a RSS feed.
* It will allow the user to store and categorize their podcasts. information on these podcasts will be stored in a local database.
## Main Components
### User Interface
* a list of the users podcasts which can be organised by custom categories and favorites
* an option to add a new podcast via RSS URL
* an option to search for new podcasts through the application
* a media player that will play the podcasts. (play,pause,next,previous buttons etc..)
### Database
* the database will be local to the users machine.
* the database will store RSS URLs for the users podcasts and where they are stored on the local machine if downloaded.
* the database will store episode information such as which episodes the user has watched
* the database will store information about each podcast such as genre
* for more information on the database see the [Database](https://github.com/pskenny/pargon-podcast/wiki/Database-Design) section of this wiki 
### Media Player
* will allow the user to play podcasts from the local machine or stream them from the RSS feeds stored in the local database
*Play button, pause button, back and forward episode, save current position button.

## Technology Stack

The technology stack consists of SQL Server Express LocalDB, UWP and .Net.

[LocalDB](https://docs.microsoft.com/en-us/sql/database-engine/configure-windows/sql-server-2016-express-localdb) is a minimal subset of files for the SQL Server Database Engine targeted for developers. The database for podcast and podcast episode information will be stored using it.

[UWP](https://docs.microsoft.com/en-us/windows/uwp/get-started/universal-application-platform-guide), Universal Windows Platform, is a Windows platform agnostic application architecture. It will provide the user interface and only target Windows 10.

[.Net Framework](https://www.microsoft.com/net/) is Windows software framework that supports multiple programming languages and simplifies Windows development significantly. This project uses C# codebase.



 
