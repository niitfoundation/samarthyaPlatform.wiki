# Steps to follow if any changes made in backend and changes to reflect in UAT environment

    docker-compose scale candidate=0 placement=0  // to stop the containers

    docker-compose build candidate placement   // build it to accommodate new changes

    docker-compose up -d candidate placement  // scale up the containers