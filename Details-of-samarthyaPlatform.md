## Description of some important modules in samarthyaPlatform

#### Basedata

- consists of the resources.js file which has to be included in MongoDB as `resources` collection by the API call `/mongo`
- this file consists of nav-menu information and icon names and path for every route needed.

#### Bin

- consists of server files for Candidate and Placement Portal

#### Config 

- consists env directory which has configurations of Development, Production environment
- then consists of appconfig.js and config.js file which are main files which contain the configurations for the application
- contains loggerconfig.js which has configurations of logger used in the application

#### DockerScripts

- wait-for-service.sh file has the script that creates docker containers once the service is up!

#### Neo4j

- All Neo4j database related directories

#### Server 

- contains all the server related files  
- ##### API - Contains all the API's required for the application to run
          