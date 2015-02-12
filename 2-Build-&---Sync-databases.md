### Syncing the Artlogic with the local database 
With the dependencies sorted, we can synch the database. Install MongoDB locally which will deploy onto port 27010 in default settings. For this proof of concept we're using Artlogic's demo feeds found at <http://feeds.artlogic.net> then run:

$ python fetch.py

which will import and parse data from the Artworks feed into your MongoDB.
A handy tool to navigate Mongodb is Robomongo, a cross platform Mongo interface.