**Customer Churn Prediction Using Artificial Neural Networks**



**Project Description**



This project develops an improved customer churn prediction system using an Artificial Neural Network (ANN), with the primary objective of demonstrating that model effectiveness depends more on the quality of the modeling process than on the choice of algorithm itself. The baseline implementation employed a technically correct ANN but relied on limited preprocessing, fixed training epochs, and evaluation primarily based on accuracy. While functional, this approach offered limited insight into generalization performance and provided insufficient support for business decision-making, particularly in identifying churned customers.



The revised approach restructures the entire modeling pipeline without changing the underlying model type. Key improvements include disciplined feature selection, a unified preprocessing pipeline to prevent data leakage, and stratified data splitting to preserve the natural class imbalance between churned and non-churned customers. The ANN architecture was enhanced to better capture nonlinear customer behavior, while regularization techniques were introduced to improve generalization.



Training was redesigned to be validation-driven, allowing the model to stop learning at an optimal point rather than at an arbitrary number of epochs. Most importantly, the evaluation framework was expanded beyond accuracy to include ROC-AUC, precision, recall, and F1-score. Probability-based threshold optimization further aligns the model’s predictions with the business goal of identifying customers at risk of churn. Collectively, these changes transform the ANN from a basic technical implementation into a robust decision-support tool suitable for managerial applications.



**Environment Setup and Requirements**



This project was developed and tested using Google Colab.



Required environment and libraries:



Python 3.8 or later



TensorFlow (Keras)



scikit-learn



pandas



numpy



matplotlib



Dependencies can be installed using:



pip install tensorflow scikit-learn pandas numpy matplotlib



**Instructions to Reproduce Results**



To reproduce the results of this project:



Download or clone the repository.



Open the notebook file churn\_ann\_improved.ipynb.



Ensure that the dataset file Churn\_Modelling.csv is located in the same directory or uploaded into the Google Colab environment.



Verify that the dataset path in the notebook is correct.



Run all cells sequentially from top to bottom.



The notebook contains all necessary preprocessing, model training, evaluation, and visualization steps.



**Steps to Train Your Own Model**



The training process begins with data preprocessing, including the removal of non-informative identifier variables, encoding of categorical features, and standardization of numerical variables using a unified preprocessing pipeline. The dataset is then split using a stratified approach to preserve the original churn distribution.



An enhanced ANN architecture is constructed with multiple hidden layers, nonlinear activation functions, and regularization mechanisms to reduce overfitting. Model training is conducted using validation-based early stopping and adaptive learning rate scheduling, allowing the network to converge at an optimal point.



Model evaluation is performed using probability-based predictions, enabling assessment through multiple performance metrics rather than accuracy alone.



**Results Summary**



The improved ANN model achieves approximately 86% accuracy and a ROC-AUC score of around 0.86 on the test dataset, indicating that it captures meaningful patterns in customer behavior and generalizes well to unseen data. Overall performance across training, validation, and test sets remains closely aligned, suggesting effective control of model complexity.



While training performance is typically expected to exceed validation performance due to direct optimization on the training data, validation accuracy in this project is observed to be comparable to, and in some epochs slightly higher than, training accuracy. This behavior is a consequence of the regularization techniques applied. During training, dropout and batch normalization intentionally introduce noise and constraints that make learning more difficult in order to improve generalization. During validation, these constraints are removed, allowing the full network to operate deterministically and resulting in marginally higher observed performance.



Crucially, the gap between training and validation performance remains small and stable, as reflected in the loss and accuracy curves. This indicates that the model is neither underfitting nor overfitting, but instead has reached a balanced learning state. From a managerial perspective, such controlled training dynamics increase confidence that the model’s predictive performance will remain robust when applied to new customer data, supporting its use as a reliable decision-support tool.



**Notes and Limitations**



The dataset used in this project is relatively small and tabular in nature, which limits the potential benefits of very deep neural network architectures. Threshold optimization demonstrated in the notebook is illustrative and should be performed on a validation dataset in real-world applications. Future extensions may incorporate cost-sensitive learning or customer lifetime value to further align predictions with business impact.

