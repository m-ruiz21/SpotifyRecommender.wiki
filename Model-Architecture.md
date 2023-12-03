The model, largely inspired by [this](https://medium.com/ilb-labs-publications/fine-tuning-bert-for-a-regression-task-is-a-description-enough-to-predict-a-propertys-list-price-cf97cd7cb98a) brilliant Medium post by Anthony Galtier, will be created using the following parts:

## A pre-trained transformer:
For our case, we will be using BERT due to its free availability in the transformers library developed by [Hugging Face](https://huggingface.co/models) as well as its more light-weight nature. Furthermore, BERT’s extensive pre-training will allow us to understand the context of the given string query.

To ensure seamless compatibility with BERT, we will also utilize BERT's tokenizer and embedder.

## An optimizer:
We will use an Adam optimizer with a 5E-5 learning rate since it is the recommended learning rate in [BERT’s paper](https://arxiv.org/pdf/1810.04805.pdf). Additionally, we will leverage the AdamW variant to introduce weight decay, which will help control overfitting and promote better generalization of our model.

## A specified loss function:
In this case, we will be using Mean Squared Error as it is an industry standard loss function for regression problems. 

## Custom output layer:
To adapt BERT for regression purposes, we will also incorporate a dense linear layer with dropout (sequential neural network), to serve as our regression layer. This custom output layer will help us transform the contextual classification of the text to continuous vector values that the Spotify recommendation engine can work with.

The regression layer will use the output from the resulting classification (CLS) token from the final hidden layer. Again, this is because BERT’s paper specified that all clarification tasks should only use the [CLS] token. 
    
    
<p align="center">
  <img src="https://github.com/m-ruiz21/SpotifyRecommender/assets/38898004/87b216eb-4122-4707-8ccd-14493125ece9" alt="Your Image" width="50%" height="auto">
</p>
