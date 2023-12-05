# Pre-Processing
## Pre-Processing Playlists
To ensure the quality of our data, each title and description we retrieve must be longer than 1 word and each playlist has to include more than 5 songs. 

## Pre-Processing Playlist Text
In regard to the playlist title and description text, BERT will not require lemmatization and stop words to be removed. [BERT’s paper](https://arxiv.org/pdf/1810.04805.pdf) specifies that the general structure of the text should not be modified since BERT relies on it to learn and interpret context. Thus, our pre-processing will only include lowercasing and removing anchor tags in descriptions.

# Data Formatting
Each playlist will have an entry with its name and the latent factors that make it up. So given a playlist with title “Chill Vibes” the example entry:

```json
"Chill Vibes": [0.213, 0.512, 0.424, 0.282]
```
The labels and their respective vectors are then be loaded, converted to tensors, and then put together into a TensorDataset. This TensorDataset will then be packed into a DataLoader object that will present the data in batches of 13 to our model (since there are 13 latent factors). 

# Data Division 
The training set makes up 70% of our available data (7,000 playlists), the validation set will makes up 20% of our available data (2,000 playlists), and the test set makes up 10% of our available data (3,000 playlists).
