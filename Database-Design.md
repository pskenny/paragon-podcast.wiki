![Database design](https://github.com/pskenny/pargon-podcast/blob/master/Resources/Database%20design.png)
# Database Design
***
[SQLite](https://sqlite.org/index.html) is a relational embedded database management system being used for this project. All information is held locally. Two tables will be used, one for channel information and another for podcast episode information.

![Database design](https://github.com/pskenny/pargon-podcast/blob/master/Resources/Database%20Diagram.svg)

***

## Field information

**Channels table**

* title - title information
* description - detailed description of podcast
* link - link to main podcast website
* language - podcast language e.g en-us
* copyright - copyright information
* lastBuildDate - date when podcast RSS was generated, see [here](http://www.faqs.org/rfcs/rfc822.html) for formatting
* pubDate - date when podcast RSS was published, see [here](http://www.faqs.org/rfcs/rfc822.html) for formatting 
* docs -  URL that points to documentation for RSS
* webMaster -  email for technical questions

**Episodes table**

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
* keywords - keywords associated with podcast content
