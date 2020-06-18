Name : Rajashekar Reddy Vemula

Class ID: 47

## Objectives
In this lesson, we will go into machine learning algorithms - Supervised Learning - Classification

### Tasks
1)Find the correlation between ‘survived’(target column) and ‘sex’ column for the Titanic use case in class. Do you think we should keep this feature?

Code: 
![code1](https://github.com/vemula1802/Python-Deeplearning/blob/master/ICP4/Documentation/code1.JPG)

Output: 
![output1](https://github.com/vemula1802/Python-Deeplearning/blob/master/ICP4/Documentation/output1.JPG)

Plot:

![plot](https://github.com/vemula1802/Python-Deeplearning/blob/master/ICP4/Documentation/Figure_1.jpeg)

- Yes, we should keep this feature due to the strong correlation with between the two.

2)Implement Naïve Bayes method using scikit-learn library

* Use dataset available in https://umkc.box.com/s/ea6wn1cidukan67t02j60nmp1ljln3kdUse train_test_split to create training and testing part

Evaluate the model on testing part using score and classification_report(y_true, y_pred)

Code: 
![code2](https://github.com/vemula1802/Python-Deeplearning/blob/master/ICP4/Documentation/code2.JPG)

Output:
![output2](https://github.com/vemula1802/Python-Deeplearning/blob/master/ICP4/Documentation/output2.JPG)

3)Implement linear SVM method using scikit library
* Use the same dataset above

* Use train_test_split to create training and testing part

* Evaluate the model on testing part using score and classification_report(y_true, y_pred)

Which algorithm you got better accuracy? Can you justify why?

Code: 
![code3](https://github.com/vemula1802/Python-Deeplearning/blob/master/ICP4/Documentation/code3.JPG)

Output:
![output3](https://github.com/vemula1802/Python-Deeplearning/blob/master/ICP4/Documentation/output3.JPG)


### -For this scenario Bayle's algorithm worked better than SVC as Bayle's accuracy is 46.15 and SVC's accuracy is 40.

[Youtube Link](https://www.youtube.com/watch?v=esAzRfy3Xs8&feature=youtu.be)