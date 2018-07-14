## Team: #5
### Name: Sravanthi Gogadi, Class ID: 9
### Name: Bhargavi Nadendla, Class ID: 21
### Youtube link: 
### Partner Wiki link: 
## Introduction:
This assignment is mainly focussed on learning the deep learning algorithms like artificial neural networks and autoencoders applied on the real world data thereby checking the loss and accuracy. We have also implemented the deep learning algorithm to text data to identify the similar words together as clusters.
### Problem 1:
Perform logistic regression on a dataset using tensorflow
### Approach:
For this problem we have used the popular **Kaggle Breast Cancer Wisconsin dataset** which has 569 data points in which 212 are diagnoised as malignant for performing Logistic Regression. There are many features of cell nuclues on which the diagnosis result is based on for example radius, smoothness, concavity and perimeter of the nucleus cell body etc. We have replaced the malignant 'M' as 1 and Benign 'B' as 0 and have performed the required data preprocessing to find the missing values and normalizing the given features.
Later we tested the dataset using various hyperparameters to reduce the loss.
### Tabulated Results
|     Optimizer        | Learning Rate |   Steps |   Loss  |
| -------------        |:-------------:|   -----:|   :---  |
| Adagrad              |    0.001      |   1500  |   1.73  |
| Gradient Descent     |    0.01       |   1000  |   0.46  |
| RMSProp              |    0.01       |   2500  |   0.085 |
| Adam                 |    0.1        |   2000  |   0.023 |        

From the above results it can be found that AdamOptimizer shows good results with reduced loss with combination of learning rate and epochs.
## Tensorflow Graph:
![](https://github.com/Sravanthi-Gogadi/PythonDeeplearningCourse/blob/master/DeepLearning/LAB1/Documentation/TensorflowGraph.png)
## Adagrad Optimizer:
### Parameters choosen:
![](https://github.com/Sravanthi-Gogadi/PythonDeeplearningCourse/blob/master/DeepLearning/LAB1/Documentation/adagrad.PNG)
### Loss Obtained:
![](https://github.com/Sravanthi-Gogadi/PythonDeeplearningCourse/blob/master/DeepLearning/LAB1/Documentation/adagradtloss.PNG)
## Gradient Descent:
### Parameters choosen:
![](https://github.com/Sravanthi-Gogadi/PythonDeeplearningCourse/blob/master/DeepLearning/LAB1/Documentation/gradparam.PNG)<br>
![](https://github.com/Sravanthi-Gogadi/PythonDeeplearningCourse/blob/master/DeepLearning/LAB1/Documentation/gradloss.PNG)
### Loss Obtained:
![](https://github.com/Sravanthi-Gogadi/PythonDeeplearningCourse/blob/master/DeepLearning/LAB1/Documentation/gradtloss.PNG)
## RMSProp Optimizer:
### Parameters choosen:
![](https://github.com/Sravanthi-Gogadi/PythonDeeplearningCourse/blob/master/DeepLearning/LAB1/Documentation/RMSPARAM.PNG)
### Loss Obtained:
![](https://github.com/Sravanthi-Gogadi/PythonDeeplearningCourse/blob/master/DeepLearning/LAB1/Documentation/RMSTLOSS.PNG)
## Adam Optimizer:
### Parameters choosen:
![](https://github.com/Sravanthi-Gogadi/PythonDeeplearningCourse/blob/master/DeepLearning/LAB1/Documentation/ADAMPARAMLOSS.PNG)
### Loss Obtained:
![](https://github.com/Sravanthi-Gogadi/PythonDeeplearningCourse/blob/master/DeepLearning/LAB1/Documentation/Adamtloss.PNG)