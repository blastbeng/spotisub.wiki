The Default API Endpoint Path is
* http://127.0.0.1:5183

| Endpoint | Details | Params |
| ------------- | ------------- | ------------- |
| /generate/artist_recommendations/<artist_name>/ | Generate artist recommendations playlists, if no artist is provided it will choose a random one from your library | None |
| /generate/artist_recommendations/all/ | Generate recommendations playlists for all the artists in your library | None |
| /generate/artist_top_tracks/<artist_name>/ | Generate artist top tracks playlists, if no artist is provided it will choose a random one from your library | None |
| /generate/artist_top_tracks/all/ | Generate top tracks playlists for all the artists in your library | None |
| /generate/recommendations | Generate a random recommendations Playlist | None |
| /import/user_playlist/<playlist_name>/ | import a random playlist from your spotify account, if no playlist is provided it will choose a random one from your library | None |
| /import/user_playlist/all | import all playlist from your spotify account | None |
| /import/saved_tracks | import a playlist with all your saved tracks from your spotify account | None |
| /database/playlist/unmatched | show a json containing all the playlists with missing songs from your subsonic database | None |
| /database/playlist/all | show a json containing all the playlists from your subsonic database | None |

## Known Issues

If you are trying to call the APIs with an artist name like "AC/DC" or a playlist name like "2024/01/05" the resulting endpoint will be generated as:

```
/generate/artist_top_tracks/AC/DC/
/generate/artist_recommendations/AC/DC/
/generate/user_playlist/2024/01/05/
```

This will result in an error, as uwsgi will understand this as a path and responds with a 404 Not Found.

### **_Special chars must be encoded._** 




Depending on the client you're using:

JavaScript
```
let value = "example/data";
let encodedValue = encodeURIComponent(value);
```

Python
```
import urllib.parse

value = "example/data"
encodedValue = urllib.parse.quote_plus(value)
```

Java
```
import java.net.URLEncoder;
String value = "example/data";
String encodedValue = URLEncoder.encode(value, "UTF-8");
```

PHP
```
$value = "example/data";
$encodedValue = urlencode($value);
```