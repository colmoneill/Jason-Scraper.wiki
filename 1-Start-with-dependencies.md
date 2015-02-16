# Jason-Scraper wiki

### Install a python virtual env
[why?](http://www.zdnet.com/article/why-choose-a-virtual-environment/) ok?   
one method would be to create a dedicated /venvs/ folder somewhere where you can find it again, an other is to create your virtual environments inside each project repo.
Whatever method you use, you can initiate a virtual env like this:

$ virtualenv 'name_of_venv-in_this_case-venv'   
$ . venv/bin/activate   
(venv) pip install -r requirements.txt   


### List of python dependencies for the app to run for legibility in this wiki.
* Flask==0.10.1
* Jinja2==2.7.3
* MarkupSafe==0.23
* Werkzeug==0.10.1
* argparse==1.2.1
* itsdangerous==0.24
* pymongo==2.8
* pytz==2014.10
* wsgiref==0.1.2

other way to to aquire these inside a virtual env:   
$ pip install flask   
$ pip install pymongo   
$ pip install pytz   

