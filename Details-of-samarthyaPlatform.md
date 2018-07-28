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

##### API 
- Contains all the API's required for the application to run
- every module has four files controller(indexing services for neo4j also), router, index.js and spec.js(testing) files 
- analysisFeeder - contains kafka related API's
- authenticateToken - contains authToken related API's
- authentication - contains authentication related API's
- candidates - consists of candidate related API's (eg. - registration etc.)
- candidateSearch - API's related to search feature in placement portal
- centres - API's related to various centres that are available
- common - consists of appConstants(contains constants used in the app) and graphConstants(Constants for neo4j graph) files 
- coordinators - API's related to coordinators
- core - API for kafka connection
- emailUtil - API's related for sending email for verification 
- jobRoles - API's related to jobRoles
- languages - API's related to languages
- locations - API's related to locations
- mongoData - API's related to mongo database (adding data)
- neo4jcon - API's related to creating neo4j instance
- professions - API's related to professions 
- profile - API's related to profiles(mongoDB) of candidates and coordinators
- profileImport - API's related to import feature available for coordinators
- qualifications - API's related to qualifications
- resources - API's related to section config of users of application
- samarthReports - API's related to the graph in coordinator portal
- skills - API's related to skills section
- users - API's related to users (registration etc.)
- index.js

##### profileAnalyse 
- this section consists of functionalities with their graphmodel files which contain the neo4j indexing services
- every module consists of four files analyser, graphmodel, graphmodel.spec,spec file
- the modules are jobPreference, personalInfoSection, placementHistorySection, projectSection, qualificationSection, skillsSection, userRegistration and workExperience. These modules collect information from the candidate and index them in neo4j graph database.

##### profileImportModule
- this module is a feature of coordinator portal where we can import profiles that are served in JSON format.

##### Services
- this is the _`main`_ module where the routes and services that are important to run the Application are written

#### Services
- this directory contains the services to run all the profile Analyzers like JobPreference, PersonalInfoSection etc.

#### Webclient
- this directory contains candidate and placement build files, node modules, e2e's, webclient/src folders
- webclient/src folder further contains app, assets and environment folders and the dom file to run candidate and coordinator portals and theme files etc.
- this directory also contains package.json file, tslint files 

#### Dockerfile and docker-compose.yml file

- these files help in keeping docker container configurations
- Dockerfile helps in building every docker container
- docker-compose.yml file contains configurations for every docker container for all the micro-services.

#### Package.json file
- this is the main package.json file for the app


