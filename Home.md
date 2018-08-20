Welcome to the Roboragi wiki! There's not a lot here yet.

To-do:
* Change PostgreSQL to something lightweight and portable like SQLite (likely document-based, no need for SQLite)
* Add proper logging with meaningful data
  * On the exception side - stack track, time, comment id if relevant
  * On the Reddit side - comment id, time, what the comment being processed was and what was found by Roboragi
* Add the ability for users to send a PM and delete or edit a comment of Roboragi's
* Actually have unit/E2E tests
  * Need to make it easy to tell when the HTML-scraped data sources change and stuff starts failing
* Standardise the data source code where possible - need to make it easier to add/extend
* Change MAL's data source to use Jikan instead, then re-add them as a primary data source
* Change all data sources to return a common objects
* Store all responses and build up a database for fast response times/reduced strain on data sources
  * Will require a rework of the DBs and the way Roboragi searches - "cached" data can be updated infrequently (once a month for most entries, once a week for ongoing entries)
  * Add double metaphone searching to get around spelling mistakes?
  * Change the way synonyms are added/managed - too much work currently, would be easier to just add a single word to a "master database"
    * Even better would be a way to have users suggest stuff themselves - maybe a website?
* Mods being able to add themselves to the "active subreddits" list automatically would be neat.
* Website with live stats would be nice - maybe expose Roboragi as an API?
* Weekly stats posts (trending, on the rise, lowering etc). Most recent stats should be in signature
* Documentation would be nice
* Having everything spun up and running in Docker would be _super_ nice - need to make it easier/cheaper to deploy/run - cloud-hosted VM not economically viable long-term.
  * Would be nice for other people wanting to learn from Roboragi
* Would be nice to bundle the "search" code as a Python library for others to use.