# Spam Detection Model
The Spam Detection Model was trained to predict if a message was normal or spam 

## Model Evaluation
The model was trained using the Naive Bayes algorithm and compared against Logisitic Regression below are the metrics for each model 

| Metric |  Naive Bayes| Logistic Regression|
|--------|-------------------|-------------------|
|Accuracy| 0.97 | 0.96|
|Ham Precision| 0.97| 0.96|
|Spam Precision| 1.00 | 1.00|
|Ham Recall| 1.00| 1.00|
|Spam Recall| 0.76| 0.70|
|Ham F1-score| 0.98| 0.98|
|Spam F1-score| 0.86| 0.83|
|True Negative| 902| 902|
|False Positive| 0| 0|
|False Negative| 32| 39|
|True Positive| 99| 92|

The Dataset is heavily imbalanced and biased towards Ham which is why the model was able to correctly predict 902 Ham messages in the test set was actually true 