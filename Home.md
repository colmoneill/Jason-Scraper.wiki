# Jason-Scraper wiki

### List of python dependencies for the app to run
* Flask==0.10.1
* Jinja2==2.7.3
* MarkupSafe==0.23
* Werkzeug==0.10.1
* argparse==1.2.1
* itsdangerous==0.24
* pymongo==2.8
* pytz==2014.10
* wsgiref==0.1.2

best to aquire these inside a virtual env and run:
$ pip install flask
$ pip install pymongo
$ pip install pytz

### Syncing the Artlogic with the local database 
With the dependencies sorted, we can synch the database. Install MongoDB locally which will deploy onto port 27010 in default settings. For this proof of concept we're using Artlogic's demo feeds found at <http://feeds.artlogic.net>

