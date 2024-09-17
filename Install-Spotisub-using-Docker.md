## Prerequisite

Create an APP on https://developer.spotify.com/dashboard and put this as redirect URI http://127.0.0.1:8080/

## Using the pushed docker image:
```
mkdir -p /opt/projects/spotisub
cd /opt/projects/spotisub
wget https://raw.githubusercontent.com/blastbeng/spotisub/main/docker-compose.yml
docker compose pull
```

Remember to modifiy the Environment variables inside docker-compose.yml.

The docker image is available at https://hub.docker.com/r/blastbeng/spotisub/tags


## Building the FlaskApp:
```
mkdir -p /opt/projects
cd /opt/projects
git clone https://github.com/blastbeng/spotisub
cd spotisub
cp .env.sample .env
docker compose build
```