# MPOS Docker

**The MPOS Docker container is for testing only.**

First you will need a currant version of docker installed and configured on your machine.

You can get the install information from [Form this link](https://docs.docker.com/)

Docker information and helpful hints [Please read here](https://github.com/wsargent/docker-cheat-sheet)

MPOS Docker Testing Container.

**Please note all data will be lost if you destroy this container**

    Install:
        docker pull nrpatten/mpos-docker
        docker run -itd -p 80:80 -p 3333:3333 nrpatten/mpos-docker
        this will expose port 80 and 3333 to your network
        You will be able to http://yourboxip/ for MPOS 
        and stratum+tcp://yourboxip:3333 for stratum

    To ssh into the container run
        docker ps
        docker inspect -f '{{ .NetworkSettings.IPAddress }}' CONTAINER ID
        ssh dockerip username: root pass: root

    Or login with Docker run:
        docker ps
        And add your CONTAINER ID
        eg: docker exec -it 013ca0ec7315 /bin/bash


Or build your own with the Git repo and docker repo

    Build:
        git clone https://github.com/nrpatten/mpos-docker mpos
        cd mpos
        docker pull nrpatten/ubuntu-mpos-base
        docker build -t nrpatten/mpos .
        docker run -itd -p 80:80 -p 3333:3333 nrpatten/mpos
        this will expose port 80 and 3333 to your network
        You will be able to http://yourboxip/ for MPOS
        and stratum+tcp://yourboxip:3333 for stratum

    To ssh into the container run
        docker ps
        docker inspect -f '{{ .NetworkSettings.IPAddress }}' CONTAINER ID
        ssh dockerip username: root pass: root

    Or login with Docker run:
        docker ps
        And add your CONTAINER ID
        eg: docker exec -it 013ca0ec7315 /bin/bash

If you have any issues please post them [HERE](https://github.com/nrpatten/mpos-docker/issues) only.

Please do not post them in the MPOS issue tracker.

**NOTE:** this is a side project and proof of concept i do not watch the mpos-docker repo for issues. But if i see any i will get to them.

If you don't want to use git's issue tracker you can chat on freenode on #mpos-docker