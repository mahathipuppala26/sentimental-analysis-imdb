# sentimental-analysis-imdb

The goal is to classify IMDB movie reviews as either positive or negative using Artificial Neural Networks (ANNs).

Input Features-

Before feeding reviews into the ANN, text must be converted into numerical vectors:

Bag-of-Words (BoW): Represents text by word counts or frequency.

TF-IDF (Term Frequency–Inverse Document Frequency): Assigns weights to words based on how important they are (frequent in a review but not common across all reviews).

Target-

The output is sentiment: Positive review → 1 , Negative review → 0

Model Approach-

Use a feedforward neural network (ANN) with:

Dense (fully connected) layers

ReLU activation in hidden layers → introduces non-linearity

Sigmoid activation in the output layer → squashes output to [0,1] (interpreted as probability of being positive).

Loss Function-

Binary Cross-Entropy Loss is used because it’s a binary classification problem.

Evaluation Metrics-

Accuracy: Measures overall correctness of predictions.

F1-Score: Balances precision and recall; important if dataset is imbalanced (e.g., more positive than negative reviews).

