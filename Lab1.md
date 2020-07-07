# Introduction:

During the Python and Deep learning lecture we learnt the basics of python (loops, functions), Classes and Web scraping, Machine learning and its techniques.
This report illustrates how each task is performed such as way of approach, techniques applied, coding and executing the output. Every task detail is elaborated in the below sections.

# Team members:

1. Rajashekar Reddy Vemula (Class ID:47)

2. Shravyala Keesari (Class ID:22)
	
3. Sai Krishna Reddy Katta (Class ID:21)
	
4. Ashish Sharma (Class ID:44)	

# Objectives: 

The main objective of this assignment is to implement all the skills and knowledge which we have learnt during the 7 lectures of python course.

1. The first question is to apply different classification techniques learnt. 

2. Second question comprises of finding the number of clusters that can be done using elbow method and to find silhouette score.
 
3. The third question consists of creating a temperature prediction model and data visualization and evaluation. 

4. The fourth question works on conversion of text classification techniques like tfidf, count vectorizer etc. 

5. The fifth question comprises of finding the best algorithm for the dataset containing both numeric and non-numeric data types. This involves performing data analysis and applying classification algorithms.

# Approaches/Methods:

We have used both supervised and unsupervised learning approaches to get the solution for these problems.

**Work Division:**

We have divided the task in such a way that one person one question and then we clubbed all ours tasks together into one single source file, a video explaining each code, a detailed report of execution.

# Question-1:

**It is important that credit card companies are able to recognize fraudulent credit card transactions so that customers are not charged for items that they did not purchase.**

**The link here is a dataset for fraud detection Link.**

**Description of the dataset**

**1)Time: Number of seconds elapsed between this transaction and the first transaction in the dataset**

**2)V1-V28: Result of a PCA Dimensionality reduction to protect user identities and sensitive features**

**a) Apply Any classification of your choice (KNN, Naïve Bayes, SVM, Random Forest, …) and report the performance**

**b) Visualize the number of samples per class (This is a binary classification, 0: Non-Fraud and 1: Fraud) and report your observation**

**c) This dataset is unbalanced meaning we don’t have equal number of samples per class. Consequently, we need specific techniques when dealing with unbalanced dataset. Please study one of the techniques or challenges we face while working on unbalanced dataset and discuss it shortly.**

**Answer:**

	Given with the credit data which contains time taken for the transaction, V1-V28 confidential info, Transaction amount and Nature of transaction (Fraud or Non-Fraud)

**Code:** 

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-1/Output%20Images/Question%201_Code%20part%201.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-1/Output%20Images/Question%201_Code%20part%202.PNG)

a. Naïve Bayes was used as the initial classification technique and resulted in a 99.30% accuracy rate.

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-1/Output%20Images/Question%201_Output_2.PNG)

b.There are 284,315 causes of real transactions and 492 cases of fraudulent transactions in our dataset, this can be visually represented as a percentage using a pie chart: 

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-1/Output%20Images/Question%201_Output_1.png)

c.	KNN is a useful technique to use for this problem since the unbalanced dataset gets split into a binary choice of real (0) and fraud (1) and thus there is not a bias towards one of the options. The test sample is then used to get a more accurate result without losing any information. Using KNN we were able to get an accuracy rate of 99.85%.
 
# Question-2:

**Apply K-means on the dataset in this link and visualize the clusters using matplotlib or seaborn.**

**Description of the dataset:**

**1)Customer_id**

**2)Age**

**3)Annual Income**

**4)Spending score**

**Our goal is to cluster our customers into buying groups based off of their Annual Income and Spending Scores**

**a. Report which K is the best using the elbow method.**

**b. Evaluate with silhouette score or other scores relevant for unsupervised approaches (before applying clustering clean the data set if needed)**

**c. Can you interpret the clustering result that you have visualized?**

**Answer:**

The Dataset given provided has five columns CustomerID, Gender, Age, Annual Income and Spending score. Of which we need to club these people based on their Annual Income and Spending.

**Code:**

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-1/Output%20Images/Question%202_Code%20part%201.PNG)  

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-1/Output%20Images/Question%202_Code%20part%202.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-1/Output%20Images/Question%202_Code%20part%203.PNG)

a. Report which K is the best using the elbow method. 

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-1/Output%20Images/Question%202_Output_2.png)

From the graph we can see after 5 clusters the graph is reduced at constant pace so we can take number of clusters as 5.

b. Evaluate  with  silhouette  score  or  other  scores  relevant  for  unsupervised  approaches (before applying clustering clean the data setif needed)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-1/Output%20Images/Question%202_Output_4.png)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-1/Output%20Images/Question%202_Output_5.png)
 
c. Can you interpret the clustering result that you have visualized?

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-1/Output%20Images/Question%202_Output_1.png)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-1/Output%20Images/Question%202_Output_3.png)

From the first graph we can clearly state that there can be only 5 clusters.

# Question-3:

**Use the dataset in this link. Predict the temperature using the weather details specified in the columns**

**Description of the dataset:**

**This dataset has 12 columns and we want to predict “Temperature (C)” using other independent variables.**

**a) Apply some Exploratory Data Analysis to draw some insight from the data**

**a) Visualize the data and draw the model line**

**b) Evaluate the model and try to interpret the performance that you get**

**Answer:**

Predicting the temperature using the weather details specified in the data set weather.csv containing 12 columns.
 
**Code:**

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-1/Output%20Images/Question%203_Code%20part%201.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-1/Output%20Images/Question%203_Code%20part%202.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-1/Output%20Images/Question%203_Code%20part%203.PNG)

1. Apply some Exploratory Data Analysis to draw some insight from the data.

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-1/Output%20Images/Question%203_Output_1.png)
 
All the features and target label has been visualized with values on X axis and no of the records in the data set on Y Axis.

2. Visualize the data and draw the model line

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-1/Output%20Images/Question%203_Output_2.png)
 
The top 3 correlated features in the data set with respect to the target label are Apparent Temperature, Wind Speed, and Wind Barring. The data of these 3 features is visualized with target label “temperature”.

3. Evaluate the model and try to interpret the performance that you get
 
![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-1/Output%20Images/Question%203_Output_3.png)

Two Models have trained for the following data set. First model with all the features and the second model with top 3 correlated features. R squared value and RMSE value has been calculated for both the models.

R squared value for the first model is 0.99

RMSE values for the first model is 0.89

R squared for the second model is 0.98 

RMSE values for the second model is 1.31

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-1/Output%20Images/Question%203_Output_4.png)

# Question-4:

**Use the dataset in this link and apply classification on that.**

**Description of the dataset:**

**The dataset is Spam Dataset and has two columns**

**1) class**

**2) text**

**You need to initially clean the text data and apply the techniques we have learned for transforming the text data into numeric format (TFIDF, Count_Vectorizer, …)**

**Evaluate the model and try to interpret the result**

**Answer:**

In this task, it is been stated to apply the classification algorithm to the data set “spam.csv” and transform the text data into numerical data using TFIDF, COUNT VECTORIZER. 

Below is the source code for it.

**Code:**

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-1/Output%20Images/Question%204_Code%20part%201.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-1/Output%20Images/Question%204_Code%20part%202.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-1/Output%20Images/Question%204_Code%20part%203.PNG)
 
First step is cleaning the text data and transforming the text data into numerical data as shown below. Unnamed columns are deleted, and numerical data is displayed. 

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-1/Output%20Images/Question%204_Output_1.png) 

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-1/Output%20Images/Question%204_Output_2.png)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-1/Output%20Images/Question%204_Output_3.png)

And the classification technique MultinomialNB is applied to calculate the accuracy score.
 
![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-1/Output%20Images/Question%204_Output_4.png)

The Accuracy score using TFIDF technique is 96.14%

Whereas for Count Vectorizer technique, the accuracy score improved to 98.12%

# Question-5:

**Pick any dataset online for the classification problem which includes both numeric and non-numeric features**

**a. Perform exploratory data analysis on the data set (it can be anything on your choice that gives insight about the dataset)**

**b. Apply the three classification algorithms Naïve Bayes, SVM and KNN on the chosen data set and report which classifier gives better result.**

**c. Try SVM with linear and non-linear kernel and report which one gives better performance**

**Answer:**

Pick any dataset online for the classification problem which includes both numeric and non-numeric features.

So here we have decided to use cars.csv data set which 8 columns and 261 rows. 

**Code:**

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-1/Output%20Images/Question%205_Code%20part%201.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-1/Output%20Images/Question%205_Code%20part%202.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-1/Output%20Images/Question%205_Code%20part%203.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-1/Output%20Images/Question%205_Code%20part%204.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-1/Output%20Images/Question%205_Code%20part%205.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-1/Output%20Images/Question%205_Code%20part%206.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-1/Output%20Images/Question%205_Code%20part%207.PNG)
 
1.	Perform exploratory data analysis on the data set (it can be anything on your choice that gives insight about the dataset).

Top three correlated features are also printed.

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-1/Output%20Images/Question%205_Output_8.png)

Scatter plot is used to plot the data for each column or feature against the target column “brand”

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-1/Output%20Images/Question%205_Output_1.png)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-1/Output%20Images/Question%205_Output_2.png)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-1/Output%20Images/Question%205_Output_3.png)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-1/Output%20Images/Question%205_Output_4.png)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-1/Output%20Images/Question%205_Output_5.png)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-1/Output%20Images/Question%205_Output_6.png)

Performed visualizations on features vs target label (brand) in the data set.  

2.	Apply the three classification algorithms Naïve Bayes, SVM and KNN on the chosen data set and report which classifier gives better result.

To apply the KNN classification we have to find the K value i.e. the number of clusters.

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-1/Output%20Images/Question%205_Output_7.png)
 
At K = 3 the value remains unchanged hence the number of cluster would be 3, with this now we can perform KNN classification algorithm.
 
K-Neighbors Accuracy training Score:  0.8509615384615384

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-1/Output%20Images/Question%205_Output_10.png)
 
Naive Bayes Accuracy Score:  0.7211538461538461

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-1/Output%20Images/Question%205_Output_9.png)

Support Vector Machines Accuracy Score:  0.7019230769230769

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-1/Output%20Images/Question%205_Output_11.png)

Among three classifiers, KNN gives the better result, which has got highest accuracy value.

3.Try SVM with linear and non-linear kernel and report which one gives better performance.

Support Vector Machines (Linear) score:  0.7548076923076923

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-1/Output%20Images/Question%205_Output_12.png)

Support Vector Machines (Non-Linear) score:  0.7019230769230769

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-1/Output%20Images/Question%205_Output_13.png)

SVM with Linear Kernel gives the more accurate result when compared with non-linear kernel.

# Data Sets:

The data sets used for performing the above tasks are provided in the below links.

Task 1 Data Set: https://umkc.app.box.com/s/6cnan5zesgntmsxzlgbjwjoiii6fywmj

Task 2 Data Set: https://umkc.app.box.com/s/lwr3s70prbe3tdifzx6fblq7wqln54xq

Task 3 Data Set: https://umkc.app.box.com/s/de9bdscv3ys9ff1sjogbfzppzy1o477a

Task 4 Data Set: https://umkc.app.box.com/s/mlmyznn0667tbgui5urnzbos1i1c48qf

Task 5 Data Set: https://www.kaggle.com/abineshkumark/carsdata

# Parameters:

There were not any strict parameters for these tasks. We have followed the instructions as stated in the tasks and performed accordingly.

# Evaluations and Discussions:

After discussions with team members, tasks are shared among us for execution. After final execution of all the programs, we discussed about the approaches and methods followed in developing the code and getting the necessary output. Each task execution is briefed in the below video link.

**Video Link:** https://youtu.be/eySrTWg4IwU

# Conclusion:

As stated in the objectives, we have successfully implemented all the tasks using the required methods. We have deployed the techniques which are learnt in the python classes. Verified the results for each task and shared the lessons learnt among the team members. 