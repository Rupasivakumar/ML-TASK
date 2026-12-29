# Email Spam Detection Using Machine Learning

## Project Overview

This project focuses on identifying whether an SMS message is Spam or Ham (Normal) using Machine Learning.

The model is trained using the SMS Spam Collection Dataset and uses TF-IDF for text feature extraction and the Naive Bayes algorithm for classification.

## Objectives

- Load and explore the SMS dataset.
- Convert text messages into numerical features using TF-IDF.
- Split the dataset into training and testing data.
- Train a Naive Bayes classification model.
- Predict whether messages are Spam or Ham.
- Evaluate the model using accuracy, precision, recall and confusion matrix.

## Technologies Used

- Python
- Google Colab
- Pandas
- Scikit-learn
- TF-IDF
- Multinomial Naive Bayes

## Dataset

**Dataset:** SMS Spam Collection Dataset

**Source:** [Kaggle - SMS Spam Collection](https://www.kaggle.com/datasets/uciml/sms-spam-collection-dataset)

The dataset contains SMS messages classified into two categories:

- **Ham:** Normal messages.
- **Spam:** Unwanted or promotional messages.

Total messages: 5,572

## Project Workflow

1. Import the required Python libraries.
2. Load the SMS dataset.
3. Explore and clean the dataset.
4. Convert messages into numerical features using TF-IDF.
5. Split the data into 80% training and 20% testing.
6. Train the Multinomial Naive Bayes model.
7. Predict Spam and Ham messages.
8. Evaluate model performance.

## Model Performance

The model achieved the following results:

| Evaluation Metric | Result |
|---|---:|
| Accuracy | 96.05% |
| Precision | 100% |
| Recall | 70.47% |

### Confusion Matrix

| | Predicted Ham | Predicted Spam |
|---|---:|---:|
| Actual Ham | 966 | 0 |
| Actual Spam | 44 | 105 |

## Sample Predictions

| SMS Message | Prediction |
|---|---|
| Congratulations! You won a free gift. | Spam |
| Hey, are you coming to college tomorrow? | Ham |

## Conclusion

The project successfully demonstrates how Machine Learning can be used for SMS spam detection.

The Multinomial Naive Bayes model achieved 96.05% accuracy on the test dataset. TF-IDF helped convert text messages into numerical features, allowing the model to classify messages as Spam or Ham.

## How to Run

1. Open the project notebook in Google Colab.
2. Download the SMS Spam Collection dataset from Kaggle.
3. Upload the `spam.csv` file when prompted.
4. Run the notebook cells in order.
5. View the predictions and model evaluation results.

## Project Type

Machine Learning | Text Classification | Beginner-Level Project
