## Executing program

* Make sure you modify the parameters inside .env file
* You'll need a spotify dev account on https://developer.spotify.com/dashboard

If you didn't use the recommended install script you will first need to run the init script:
```
cd /opt/projects/spotisub
docker exec -it spotisub bash
./first_run.sh
exit
```
or
```
cd /opt/projects/spotisub
docker exec -it spotisub ./first_run.sh
```
This is necessary, to generate the cache file used by spotify authentication

Run as Flask App with docker compose:
```
cd /opt/projects/spotisub
docker compose up
```

## Using with Navidrome

Sample docker-compose file using Navidrome

Remember to always run the init sh as described before:
* docker compose exec -it spotisub /home/user/spotisub/first_run.sh --interactive --tty

```
services:
    navidrome:
        container_name: navidrome
        image: deluan/navidrome:latest
        user: 1000:1000
        ports:
            - "4533:4533"
        environment:
            ND_SCANSCHEDULE: "@every 1m"
            ND_LOGLEVEL: "info"
            ND_SESSIONTIMEOUT: "24h"
            ND_BASEURL: "/music"
            ND_MUSICFOLDER: /music
            ND_PLAYLISTSPATH: playlist
            ND_SPOTIFY_ID: xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
            ND_SPOTIFY_SECRET: xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
            ND_LASTFM_APIKEY: xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
            ND_LASTFM_SECRET: xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
            ND_ENABLETRANSCODINGCONFIG: true
            ND_MAXSIDEBARPLAYLISTS: 50
        volumes:
            - "./data:/data"
            - "/music:/music:ro"
        deploy:
            restart_policy:
                condition: on-failure
                delay: 5s
                max_attempts: 3
                window: 120s
        networks:
            - ndspotisubnet
        labels:
            - "com.centurylinklabs.watchtower.enable=true"
    spotisub:
        container_name: spotisub
        user: 1000:1000
        environment:
            - PUID=1000
            - PGID=1000
            - TZ=Europe/Rome
            - SPOTIPY_CLIENT_ID=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
            - SPOTIPY_CLIENT_SECRET=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
            - SPOTIPY_REDIRECT_URI=http://127.0.0.1:8080/
            - SUBSONIC_API_BASE_URL=/music
            - SUBSONIC_API_HOST=http://navidrome
            - SUBSONIC_API_PORT=4533
            - SUBSONIC_API_USER=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
            - SUBSONIC_API_PASS=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
            - ITEMS_PER_PLAYLIST=100
            - NUM_USER_PLAYLISTS=5
            - ARTIST_GEN_SCHED=2
            - RECOMEND_GEN_SCHED=8
            - PLAYLIST_GEN_SCHED=6
            - SAVED_GEN_SCHED=24
            - SCHEDULER_ENABLED=1
            - SPOTDL_ENABLED=0
            - SPOTDL_FORMAT="/music/{artist}/{artists} - {album} ({year}) - {track-number} - {title}.{output-ext}"
            - LOG_LEVEL=20
        image: "blastbeng/spotisub:latest"
        pull_policy: build
        build:
          context: ./spotisub
          dockerfile: Dockerfile
        restart: always
        networks:
            - ndspotisubnet
        volumes:
            - "./cache:/home/user/spotisub/cache"
        #    - "/path/to/your/music:/music" !!! REQUIRED IF SPOTDL IS ENABLED !!!
        ports:
            - 50811:50811
        healthcheck:
            test: ["CMD", "curl", "-f", "http://127.0.0.1:50811/utils/healthcheck"]
            interval: 15s
            timeout: 5s
            retries: 12
        labels:
            - "com.centurylinklabs.watchtower.enable=true"
networks:
  ndspotisubnet:
```