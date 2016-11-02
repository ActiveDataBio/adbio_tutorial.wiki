#Using Adbio

##Host
The host of Adbio will be responsible for setting up the repo.properties file and running the server. There are a couple of ways to run the server. The first is using docker, the other is cloning the Adbio repository.(link coming soon)

First explaining the repo.properties file. This is a java properties file with json text that contains the configuration for the projects the host wishes to deploy with the server. 
```
repo={"host":"https://github.com"\,"repos":["ActiveDataBio/ADB-User-Study.git"\,"ActiveDataBio/Prochlorococcus.git"]\, "api":"https://api.github.com"}
```
Each git host will need a line starting with ```repo```. The json has 3 properties host,repos, and api. The host is git host, repos is an array of strings that represent the path to the git file for the repository. Api is how to access the api for the host.
 
##Developer