### Current Instructions
Currently Mobility Map is only a repository project -- we do not have a production environment. This is okay, you can still run the app by installing it locally.

You will need:
 - [Python 2.7](https://www.python.org/downloads/release/python-279/)
 - [Pip](https://pip.pypa.io/en/stable/installing.html)
 - [postgis](http://postgis.net/install/)
 - [git](http://git-scm.com/book/en/v2/Getting-Started-Installing-Git)

Reminder: These instructions try to be agnostic between CLI and GUI development practices. Please use whichever method suits you best and let us know if the instructions don't make sense for you. Hints are used to show the CLI Bash commands associated with each step.

1. After initial installations, clone this git repository locally. (hint: "git clone https://github.com/codeforsanjose/mobilitymap.git")
2. From within the top of the cloned directory, install requirements using pip. (hint: "pip install -r requirements.txt")
3. Change to the "src" directory within the repo.
4. Copy project/local_settings.py.template to project/local_settings.py. (hint: "cp project/local_settings.py.template project/local_settings.py")
4. Use the runserver command with manage.py using python. (hint: "python manage.py runserver")
5. View the website in your browser at "localhost:8000". 

This will be lacking GIS data. You will need to configure postgis locally and in the src/project/local_settings.py file in order to use it. More details to come.

### Old Heroku Instructions
1. Go to github.com/vta-mobility-map
2. Create a tag for the master branch at the commit that has been approved to be deployed.
3. Merge the tagged commit to the "deploy" branch.
4. Go into local vtamobilitymap repository
5. git checkout deploy
6. git pull origin deploy (git reset origin/master --hard if necessary)
7. 'git push heroku master'. This command is for a production deployment.