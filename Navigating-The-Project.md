The Project is broken down into two repositories:
1. The API / model repository. 
2. The (front-end repository)[https://github.com/m-ruiz21/SpotifyRecommender-FrontEnd].

Within this repository, it's broken up into the following folders:
- [common](https://github.com/m-ruiz21/SpotifyRecommender/tree/master/common): this includes all the models used throughout the project.
- [data](https://github.com/m-ruiz21/SpotifyRecommender/tree/master/data): this includes the data.
- [data_fetcher](https://github.com/m-ruiz21/SpotifyRecommender/tree/master/data_fetcher): the module that fetches the actual data
    - Includes the code for the proxies for reference as well.
- [data_filer](https://github.com/m-ruiz21/SpotifyRecommender/tree/master/data_filter): the module that cleans up the collected data.
- [env](https://github.com/m-ruiz21/SpotifyRecommender/tree/master/env): the virtual environment
- [interface](https://github.com/m-ruiz21/SpotifyRecommender/tree/master/interface): The auth module (deprecated)
- [model](https://github.com/m-ruiz21/SpotifyRecommender/tree/master/model): The model and its API.