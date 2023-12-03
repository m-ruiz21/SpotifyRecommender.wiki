# Pre-Processing
## Pre-Processing Playlists
To ensure the quality of our data, each title and description we retrieve must be longer than 1 word and each playlist has to include more than 5 songs. 

## Pre-Processing Playlist Text
In regard to the playlist title and description text, BERT will not require lemmatization and stop words to be removed. [BERT’s paper](https://arxiv.org/pdf/1810.04805.pdf) specifies that the general structure of the text should not be modified since BERT relies on it to learn and interpret context. Thus, our pre-processing will only include lowercasing and removing anchor tags in descriptions.