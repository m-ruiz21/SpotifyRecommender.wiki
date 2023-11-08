# Table of Contents
- [Purpose](#Purpose)
- [Design](#Design)
- [Routes](#Routes)
    - [Search Playlists](#Search-Playlists)
    - [Get Playlist Features](#Get-Playlist-Features)


# Purpose
One of the biggest challenges when it comes to scraping any sort of data is going around rate limits. Unfortunately for us, the Spotify rate limit only allows about 1,000 requests in a 30 second window. 
This rate is quite generous; however, we still need to make 1 million requests total (1 to search and 1 to gather song features). So, even if we were to cut it close to 999 requests every 30 seconds, considering a hypothetical response time of 50ms, it would still take us about 10-20 hours of processing time to retrieve all the playlist information we want. 

Although we could hypothetically keep a VM or personal machine retrieving data for 10-20 hours straight, a more practical solution would be to use a proxy pool to fool the Spotify API into thinking they’re getting a few requests from multiple apps across multiple users. 

This can be implemented through the use of [Serverless Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/functions-overview?pivots=programming-language-csharp). This is because every time we call our HTTP triggered Azure Functions, the function will run with a [random IP address (from its set of available IP addresses) that can change at any time](https://learn.microsoft.com/en-us/azure/azure-functions/ip-addresses?tabs=portal). Furthermore, each Azure function is [free for the first 1 million requests](https://azure.microsoft.com/en-us/pricing/details/functions/), so they’ll be able to perfectly serve as our proxies for absolutely no cost.

# Design
The proxies are 8 Azure Functions distributed across 3 different regions and 6 different Spotify applications / accounts.

![image](https://github.com/m-ruiz21/SpotifyRecommender/assets/38898004/ab05e09c-d09d-434d-8c65-771ea80a1967)

# Routes
## Search Playlists
Will search for the playlist given the term and return 10 results.

### Search Playlists Request
```js
GET {azure function name}/api/playlist_search/{search query}
```

### Search Playlist Resposne
```js
200 Ok
```
```json
[
    {
        "id": "1KjoyKYqdJgGoBAIhGYs72",
        "name": "chill",
        "description": ""
    },
    {
        "id": "37i9dQZF1EVHGWrwldPRtj",
        "name": "Chill Mix",
        "description": "<a href=spotify:playlist:37i9dQZF1EIVyWVIFafx7W>Dave</a>, <a href=spotify:playlist:37i9dQZF1EIVYZ5o7aZ0c1>Rema</a>, <a href=spotify:playlist:37i9dQZF1EIVOlGHvpBwBH>Tyler, The Creator</a> and more"
    },
    {
        "id": "37i9dQZF1DWTkxQvqMy4WW",
        "name": "Chillin' on a Dirt Road",
        "description": "Country music to get you back to the basics."
    },
    {
        "id": "37i9dQZF1EIfH4we62RxMe",
        "name": "Chill Late Night Mix",
        "description": "Chill Late Night music picked just for you"
    },
    {
        "id": "37i9dQZF1DX8Uebhn9wzrS",
        "name": "chill lofi study beats",
        "description": "The perfect study beats. Find your focus, crush your productivity."
    },
    {
        "id": "6IKQrtMc4c00YzONcUt7QH",
        "name": "Chill  Vibes 2023 🌙",
        "description": "Just chill & relax... (Follow us on <a href=\"https://www.instagram.com/electropose/\">Instagram @electropose</a>)"
    },
    {
        "id": "37i9dQZF1DX6VdMW310YC7",
        "name": "Chill Tracks",
        "description": "Softer kinda <a href=\"spotify:genre:edm_dance\">dance</a>."
    },
    {
        "id": "37i9dQZF1EIgoYQUuS02Ii",
        "name": "Chill Morning Mix",
        "description": "Chill Morning music picked just for you"
    },
    {
        "id": "37i9dQZF1DX4WYpdgoIcn6",
        "name": "Chill Hits",
        "description": "Kick back to the best new and recent chill hits."
    },
    {
        "id": "37i9dQZF1EIdifkW9PRMJa",
        "name": "Chill Rap Mix",
        "description": "Chill Rap music picked just for you"
    }
]
```

## Get Playlist Features
### Get Playlist Features Request
```js
GET {azure function name}/api/playlist_rating/{search query}
```

### Get Playlist Features Response
```js
200 Ok
```
```json
{
    "acousticness": 0.5358000000000002,
    "danceability": 0.6901,
    "energy": 0.4541799999999999,
    "instrumentalness": 0.12681249439999998,
    "liveness": 0.187346,
    "loudness": -10.66438,
    "speechiness": 0.11095799999999999,
    "tempo": 111.85086000000001,
    "valence": 0.41833800000000004
}
```

## Errors
The API will return the API error (400, 500, etc.) and ONLY the error message as the response body.

**Example**

```js
400 Bad Request
```
```json 
"Failed to retreive task type. Please provide a valid task type in route"
```