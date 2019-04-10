# Quick guide to setting up python environment on MacOS

<strike>I am using `python3` for this project. To set up with HomeBrew type in:
`brew install python3`</strike>

Please use the bundle provided on `python.org`. The version of `TkAgg` in HomeBrews version is to old and riddled with bugs.

I needed to create a folder:
`sudo mkdir /usr/local/Frameworks`

Then I'm using `virtualenvwrapper` to wrap the python wheels.
`mkvirtualenv -p python3 NAME-OF-ENVIRONMENT`

Then install all the wheels:
`pip install -r requirements.txt`