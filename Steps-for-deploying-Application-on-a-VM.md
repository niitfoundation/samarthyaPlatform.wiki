# Steps - 

1. Install Docker and Node
2. Git clone repository (samarthyaPlatform - UAT-1 branch) - NIIT Foundation Organisation
3. Docker Steps -
    i). docker-compose build mongodb neo4j zookeeper kafka jobpreference workexperience project qualification skill userregister profileinfo profileimport placementHistory

    ii). docker-compose up -d mongodb neo4j zookeeper kafka

    iii). docker-compose up -d jobpreference workexperience project qualification skill userregister profileinfo profileimport placementHistory

4. npm run candidate-npm-install
5. npm run placement-npm-install
6. npm install
7. npm run candidate-ng-build
8. npm run placement-ng-build
9. docker-compose build candidate placement
10. docker-compose up -d candidate placement
11. Insert Mongo and Neo4j dump