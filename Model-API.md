# Get Prediction Request
```js
POST /predict
```
```json
{ 
    "playlist_name": "chill beach vibes"
}
```

# Get Prediction Response:
The API returns something similar to the AudioFeatures model:
```py
class AudioFeatures(IApiModel):
    acousticness: float = 0.0 
    danceability: float = 0.0
    duration_ms: float = 0    
    energy: float = 0.0
    instrumentalness: float = 0.0
    key: int = 0
    liveness: float = 0.0
    loudness: float = 0.0
    mode: float = 0
    speechiness: float= 0.0
    tempo: float = 0.0
    time_signature: float = 0
    valence: float = 0.0
```