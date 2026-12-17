# Data-201-Final-Project

# Can Chemistry Predict a Great White Wine?

Final project for DATA 201: Neural Networks in Practice

**Data source:** https://archive.ics.uci.edu/dataset/186/wine+quality (UCI Machine Learning Repository, white wine file only)

## Description
This project predicts whether a white wine is "good" from 11 predictors. A wine counts as good if its quality score is 7 or higher. This is a variable I created from the original `quality` score. The data started with 4,898 wines. After removing 937 duplicate rows, we had 3961 observations left with no missing values. Only about 21% of the wines are good, so the classes are imbalanced, which means I needed to stratify. I compared a logistic regression baseline against a neural network with one hidden layer, and tuned the number of hidden units and the learning rate using cross-validation on the training data. 

## Main finding
The neural network (5 hidden units, learning rate 0.001) and the logistic regression performed almost the same on the test set. The neural network was slightly better, but both models missed most of the good wines. Since the extra complexity gained almost nothing, logistic regression is the more practical choice. Before being used in the real world, it should be tested on wines from other regions, grape varieties, and vintages, with quality scores from multiple tasters.

## Final results (test set)

| Model | Test accuracy | Test recall |
|---|---|---|
| Logistic regression (baseline) | 0.806 | 0.311 |
| Neural network (5 hidden units, lr = 0.001) | 0.809 | 0.369 |

Recall is the number of good wines that the model found.


## Files
The CSV File titled winequality-white.csv is the original dataset. The other CSV file titled wine_quality_white(with good variable (new target) is the CSV file with the new target variable that I created, just for reference, and the duplicate rows removed as well. 
