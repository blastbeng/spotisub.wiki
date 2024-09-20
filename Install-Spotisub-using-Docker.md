## Prerequisite

Create an APP on https://developer.spotify.com/dashboard and put this as redirect URI http://127.0.0.1:8080/

## Using the installation script (Recommended):
```
wget https://raw.githubusercontent.com/blastbeng/spotisub/main/install_scripts/install_spotisub_docker.sh
chmod +x ./install_spotisub_docker.sh
./install_spotisub_docker.sh
```

The install script will ask for the needed parameters, take care of creating the working dir and the compose file.


## Manual installation:
1. Pull the image:
```
mkdir -p /opt/projects/spotisub
cd /opt/projects/spotisub
wget https://raw.githubusercontent.com/blastbeng/spotisub/main/docker-compose.yml
docker compose pull
```

2. Run the init script:
```
docker compose up -d
cd /opt/projects/spotisub
docker exec -it spotisub ./first_run.sh
docker compose down
```
This is necessary, to generate the cache file used by spotify authentication

Remember to modifiy the Environment variables inside docker-compose.yml.

The docker image is available at https://hub.docker.com/r/blastbeng/spotisub/tags

NOTE: If you want to use the latest untested features, just use the **dev** tag inside your dockerfile