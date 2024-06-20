# Basic Setup
## Download
The best way to obtain backend and get it up and running is by pulling a docker image from [docker hub](https://hub.docker.com/repository/docker/nucleusbeast/elektropolnilnice-backend/general) where you can find our release docker image. To get the image on your machine simply use the command for pulling the image: `docker pull IMAGE_NAME:VERSION`.
## Prerequisites
For this to work you will require [Docker](https://www.docker.com/)
## Running the backend
To run the pulled image just use the `docker run IMAGENAME:VERSION` command. You may also wish to run the image with a container name and host port like this: `docker run -d --name CONTAINER_NAME -p HOST_PORT:$CONTAINER_PORT IMAGE_NAME`. We would recomend to use a port of 3000 `HOST_PORT: 3000`

We would recomend the installation of our custom front-end solution which you can find [here](https://github.com/iMinusPlus/polnilnice-frontend).