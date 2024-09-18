## Prerequisite

Create an APP on https://developer.spotify.com/dashboard and put this as redirect URI http://127.0.0.1:8080/

## Using the installation script (Recommended):
```
wget https://raw.githubusercontent.com/blastbeng/spotisub/main/install_scripts/install_spotisub_docker.sh
chmod +x ./install_spotisub_docker.sh
./install_spotisub_docker.sh
```

The install script will ask for the needed parameters, take care of creating the working dir and the compose file.


## Using the pushed docker image:
```
mkdir -p /opt/projects/spotisub
cd /opt/projects/spotisub
wget https://raw.githubusercontent.com/blastbeng/spotisub/main/docker-compose.yml
docker compose pull
```

* You'll need a spotify dev account on https://developer.spotify.com/dashboard

Run the init script:
```
cd /opt/projects/spotisub
docker compose up -d
docker exec -it spotisub bash
./first_run.sh
exit
docker compose down
```
or
```
docker compose up -d
cd /opt/projects/spotisub
docker exec -it spotisub ./first_run.sh
docker compose down
```
This is necessary, to generate the cache file used by spotify authentication

Remember to modifiy the Environment variables inside docker-compose.yml.

The docker image is available at https://hub.docker.com/r/blastbeng/spotisub/tags


## Building the FlaskApp using docker:
```
mkdir -p /opt/projects
cd /opt/projects
git clone https://github.com/blastbeng/spotisub
cd spotisub
cp .env.sample .env
docker compose build
```