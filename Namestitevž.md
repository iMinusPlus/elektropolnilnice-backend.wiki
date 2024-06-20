# Enostavna nastavitev
## Prenos
Najboljši način pridobitve backenda in vzpstavitev le tega je z pullanjem docker slike iz [docker huba](https://hub.docker.com/repository/docker/nucleusbeast/elektropolnilnice-backend/general) kjer lahko najdemo zadnjo docker sliko. Za pridobitev slike enostavno uporabimo ukaz za pullanje slik: `docker pull IMAGE_NAME:VERSION`.

## Predpogoji
Za uporabo zalednega dela je potreben [Docker](https://www.docker.com/)

## Zagon zalednega dela

To run the pulled image just use the `docker run IMAGENAME:VERSION` command. You may also wish to run the image with a container name and host port like this: `docker run -d --name CONTAINER_NAME -p HOST_PORT:$CONTAINER_PORT IMAGE_NAME`. We would recomend to use a port of 3000 `HOST_PORT: 3000`

We would recomend the installation of our custom front-end solution which you can find [here](https://github.com/iMinusPlus/polnilnice-frontend).