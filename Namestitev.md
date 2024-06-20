# Enostavna nastavitev
## Prenos
Najboljši način pridobitve backenda in vzpstavitev le tega je z pullanjem docker slike iz [docker huba](https://hub.docker.com/repository/docker/nucleusbeast/elektropolnilnice-backend/general) kjer lahko najdemo zadnjo docker sliko. Za pridobitev slike enostavno uporabimo ukaz za pullanje slik: `docker pull IMAGE_NAME:VERSION`.

## Predpogoji
Za uporabo zalednega dela je potreben [Docker](https://www.docker.com/)

## Zagon zalednega dela

Za zagon dobljene slike je potrebno uporabit docker ukaz `docker run IMAGENAME:VERSION`. Slika se lahko požene tudi z imenom containerja in portom z ukazom na primer: `docker run -d --name CONTAINER_NAME -p HOST_PORT:$CONTAINER_PORT IMAGE_NAME`. Priporočena je uporaba porta 3000 `HOST_PORT: 3000`

Prav tako je priporočljiva uporaba našega čelnega dela ki ga lahko najdemo [tukaj](https://github.com/iMinusPlus/polnilnice-frontend).