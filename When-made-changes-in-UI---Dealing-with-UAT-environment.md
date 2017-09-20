# steps to follow if any changes made in UI and changes to reflect in UAT environment

    rm -rf webclient/candidate/node_modules (in samarthyaPlatform)

    npm run candidate-npm-install (from samarthyaPlatform)

    npm run candidate-ng-build (from samarthyaPlatform)

    sudo docker-compose build candidate

    sudo docker-compose scale candidate=0  // to bring down candidate container

    sudo docker ps -a 

    sudo docker-compose scale candidate=1  // to scale up the container

    sudo docker ps -a