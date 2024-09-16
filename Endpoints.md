The Default API Endpoint Path is
* http://127.0.0.1:50811

| Endpoint | Details | Params |
| ------------- | ------------- | ------------- |
| /generate/artist_recommendations/<artist_name>/ | Generate artist recommendations playlists, if no artist is provided it will choose a random one from your library | None |
| /generate/artist_recommendations/all/ | Generate recommendations playlists for all the artists in your library | None |
| /generate/artist_top_tracks/<artist_name>/ | Generate artist top tracks playlists, if no artist is provided it will choose a random one from your library | None |
| /generate/artist_top_tracks/all/ | Generate top tracks playlists for all the artists in your library | None |
| /generate/recommendations | Generate a random recommendations Playlist | None |
| /import/user_playlists | import a random playlist from your spotify account | None |
| /import/user_playlists/all | import all playlist from your spotify account | None |
| /import/saved_tracks | import a playlist with all your saved tracks from your spotify account | None |
| /database/unmatched_songs | show a json containing all the missing songs from your subsonic database | None |