describe how your front-end would communicate with your engine: list and describe your APIs. This is only your initial design, you can change them again later, but you should start thinking about and designing how your front end will communicate with your engine. If you're using existing OS subsystem(s) or 3rd-party SDK(s) to implement your engine, describe how you will interact with these.

## Identify Song Clip - Query Custom ML Model
Flask API endpoint to call our machine learning model. Requires the URI of a sound clip posted to a databse. Returns the song label.

Endpoint: GET /identifysong/

Request Parameters (JSON):

| Key | Type | Value |
| ----|------|------ |
| URI | String | The URI of the sound byte on an external database |

Returns (JSON): Artists and Title of input audio clip

| Key | Type | Value |
| ----|------|------ |
| URI | String | The URI of the sound byte on an external database |
| Song_Name | String | The name of the song sent to the ML model. |

## Get Song Information
Calls AWS backend search engine to retrieve relevant movie/song information
Returns relevant information about movies containing a given song.

Endpoint: GET /songinfo/

Request Parameters (JSON):

| Key | Type | Value |
| ----|------|------ |
| Song_Name | String | The name of the song on which movie data is desired. |

Returns (JSON): 

| Key | Type | Value |
| ----|------|------ |
| Song_Name | String | The name of the song on which movie data is desired. |
| MovieData | String Objects | An array of movies in which the song has been used and each movie's data. |

Here's a breakdown of the movieData

| Key | Type | Value |
| ----|------|------ |
| Movie_Name | String | The name of the song on which movie data is desired. |
| Director | String | The director of the movie |
| Year | Integer | The year the movie was released |
| Timestamp | String | The time the song is played in the movie (HH:MM) |

## 

### Open Song in 3rd Party Apps
Ability to open up song/movie [info] in other applications (e.g. spotify, youtube, google)

Returns: relevant information about a given song.



