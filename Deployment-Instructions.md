1. Go to github.com/vta-mobility-map
2. Create a tag for the master branch at the commit that has been approved to be deployed.
3. Merge the tagged commit to the "deploy" branch.
4. Go into local vtamobilitymap repository
5. git checkout deploy
6. git pull origin deploy (git reset origin/master --hard if necessary)
7. 'git push heroku master'. This command is for a production deployment.