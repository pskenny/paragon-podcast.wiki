![Database design](https://github.com/pskenny/pargon-podcast/blob/master/Resources/Database%20design.png)
# Database Design
***
[Microsoft SQL Server Express](https://www.microsoft.com/en-ie/sql-server/sql-server-editions-express) is a relational database management system being used for this project. All information is held locally. Two tables will be used, one for channel information and another for podcast episode information.

![Database design](https://github.com/pskenny/pargon-podcast/blob/master/Resources/Database%20Diagram.svg)

***

## Field information
Channels table
* title - title information
* description - detailed description of podcast
* link - link to main podcast website
* language - podcast language e.g en-us
* copyright - copyright information
* lastBuildDate - date when podcast RSS was generated, see [here](http://www.faqs.org/rfcs/rfc822.html) for formatting
* pubDate - date when podcast RSS was published, see [here](http://www.faqs.org/rfcs/rfc822.html) for formatting 
* docs -  URL that points to documentation for RSS
* webMaster -  email for technical questions
* itunes_author - author information
* itunes_subtitle - description of podcast show
* itunes_summary - description of podcast show
* itunes_owner_name - owner information
* itunes_owner_email - owner email address
* itunes_explicit - Whether podcast episode has explicit content e.g Yes/No
* itunes_image - podcast image
* itunes_category - podcast category

Episodes table
* id - primary key
* channel_id - foreign key referencing podcast channel
* title - title information
* link - URL to main podcast website 
* guid - optional tag for audio file location
* description - detailed description of podcast show
* enclosure_url - audio file location
* enclosure_length - audio file length in bytes
* enclosure_type - audio file type e.g audio/mpeg
* category - podcast category
* pubDate - date when podcast RSS was published, see [here](http://www.faqs.org/rfcs/rfc822.html) for formatting 
* itunes_author - Author information
* itunes_explicit - Whether podcast episode has explicit content e.g Yes/No
* itunes_subtitle - description of podcast show
* itunes_summary - description of podcast show
* itunes_duration - length of podcast episode in HH:MM:SS formatting
* keywords - keywords associated with podcast content
