# Disaster Tweet Classification

> **Model on Hugging Face:** [elsayedelmandoh/twitter-disaster-classifier](https://huggingface.co/elsayedelmandoh/twitter-disaster-classifier) - the trained Keras LSTM, a model card with the run's accuracy and F1, and the exact preprocessing the weights expect.


## Figure

![Naive Bayes confusion matrix](docs/images/fig-disaster-tweets-nb-confusion.png)

*The notebook's confusion matrix for the tuned TF-IDF and Naive Bayes pipeline on the validation split: 700 and 787 correct, 157 and 93 wrong.*

## Table of Contents

- [Project Overview](#project-overview)
- [Kaggle Notebook](#kaggle-notebook)
- [Data](#data)
- [Data Exploration](#data-exploration)
- [Data Preparation](#data-preparation)
- [Model Building](#model-building)
- [Model Evaluation](#model-evaluation)
- [Save Model](#save-model)
- [Load Model](#load-model)
- [How to Use](#how-to-use)
- [Contributing](#contributing)
- [Author](#author)

## Project Overview

Developed a sentiment analysis pipeline to classify disaster tweets, utilizing NLTK for text preprocessing and TF-IDF for feature extraction. Implemented a Naive Bayes classifier, targeting approximately 85% accuracy. Additionally, trained a deep learning LSTM model, achieving an accuracy of 85% on the tweets.


## Kaggle Notebook

Kaggle notebook: [twitter-disaster-tfidf-vs-lstm](https://www.kaggle.com/code/elsayedelmandoh/twitter-disaster-tfidf-vs-lstm) - both models retrained from the raw CSVs in a fresh Kaggle run, with accuracy, precision, recall and F1 for each.

Weights & Biases: [twitter-disaster-tfidf-vs-lstm](https://forge.coreweave.com/wandb/elsayedelmandoh7/twitter-disaster-tfidf-vs-lstm) - the logged run.

## Data

The dataset used for this project is sourced from [Kaggle](https://www.kaggle.com/competitions/nlp-getting-started/data). It consists of labeled tweets with information about whether they are related to a disaster or not.

## Data Exploration

The project starts with importing and exploring the dataset, including visualizations of the distribution of the number of tokens and the average token length in each text.

## Data Preparation

Text data preprocessing involves handling missing data, noise removal (removing URLs and stopwords), and balancing the target classes.

## Model Building

The project utilizes a pipeline that includes TF-IDF vectorization and a Naive Bayes classifier. Hyperparameter tuning is performed using Grid Search to find the best combination of hyperparameters.

## Model Evaluation

The final model is evaluated on a test set, and metrics such as accuracy, a classification report, and a confusion matrix are provided. The results are visualized for better interpretation.

## Save Model

The best-performing model is saved for future use. It can be loaded and used to classify new tweets.

## Load Model

The best-performing model is loaded for test on new data, to classify new tweets.

## How to Use

1. **Clone the repository:**
   ```bash
   git clone https://github.com/elsayedelmandoh/twitter_disaster_classifier.git

2. **Open the notebook:**
   twitter_disaster_classifier.ipynb

## Contributing

Contributions are welcome! If you have suggestions, improvements, or additional content to contribute, feel free to open issues, submit pull requests, or provide feedback. 

## Author

Elsayed Elmandoh - NLP/LLM Engineer - [elsayedelmandoh.github.io](https://elsayedelmandoh.github.io/)
