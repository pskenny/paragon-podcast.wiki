![technologies](https://github.com/pskenny/pargon-podcast/blob/master/Resources/Technologies.png)
# Technologies
***
## Language
***
We have chosen C# as the Primary language to write this project in. The project will be developed as a [Universal Windows Platform](https://docs.microsoft.com/en-us/windows/uwp/get-started/universal-application-platform-guide) Application (UWP) we have chosen C# as we would like to further our knowledge and proficiency with C# also allows us to develop an intuitive user interface for our application with ease. A UWP application also allows us to implement windows media player into our UI as a means to play the users podcast. Being a UWP also allows us to easily deploy our application on the windows store once complete. 

## Database
***
For the database this application we have decided to use [SQLite](https://www.sqlite.org/index.html) as it will provide us with a light weight database that provides all we will need for the application. It has zero configuration to get started, can operate with a single database file and is extremely compact.

## Media Player
***
For the media player we have decided to use UWP's built in [media player](https://docs.microsoft.com/en-us/windows/uwp/design/controls-and-patterns/media-playback) based of windows media player we chose this due to it already being a usable feature of UWP and will provide simple implementation in our us. 
## RSS
***
The podcasts will be retrieved via RSS Url which contains the audio file and podcast meta data.This data which will be used to organize the podcasts within the application.These url's will be saved in the database and checked on application launch to update the podcast episode list.

