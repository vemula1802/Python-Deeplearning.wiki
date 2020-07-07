Python and Deep Learning Course

Project Exam-1 Execution Report


Introduction:

During the Python and Deep learning lecture we learnt the basics of python (loops, functions), Classes and Web scraping, Machine learning and its techniques.
This report illustrates how each task is performed such as way of approach, techniques applied, coding and executing the output. Every task detail is elaborated in the below sections.

Team members:

Name	Class Id
Rajashekar Reddy Vemula	47
Shravyala Keesari	22
Sai Krishna Reddy Katta	21
Ashish Sharma	44


 Objectives: 

The main objective of this assignment is to implement all the skills and knowledge which we have learnt during the 7 lectures of python course.
The first question is to apply different classification techniques learnt. Second question comprises of finding the number of clusters that can be done using elbow method and to find silhouette score. The third question consists of creating a temperature prediction model and data visualization and evaluation. The fourth question works on conversion of text classification techniques like tfidf, count vectorizer etc. The fifth question comprises of finding the best algorithm for the dataset containing both numeric and non-numeric data types. This involves performing data analysis and applying classification algorithms.

Approaches/Methods

We have used both supervised and unsupervised learning approaches to get the solution for these problems.

Work Division:
We have divided the task in such a way that one person one question and then we clubbed all ours tasks together into one single source file, a video explaining each code, a detailed report of execution.


Task 1

	Given with the credit data which contains time taken for the transaction, V1-V28 confidential info, Transaction amount and Nature of transaction (Fraud or Non-Fraud)

Code: 
 

 
a.	Naïve Bayes was used as the initial classification technique and resulted in a 99.30% accuracy rate.

  

b.	There are 284,315 causes of real transactions and 492 cases of fraudulent transactions in our dataset, this can be visually represented as a percentage using a pie chart: 
c.	KNN is a useful technique to use for this problem since the unbalanced dataset gets split into a binary choice of real (0) and fraud (1) and thus there is not a bias towards one of the options. The test sample is then used to get a more accurate result without losing any information. Using KNN we were able to get an accuracy rate of 99.85%.

 













Task 2
The Dataset given provided has five columns CustomerID, Gender, Age, Annual Income and Spending score. Of which we need to club these people based on their Annual Income and Spending.
Code:   
a.	Report which K is the best using the elbow method. 

From the graph we can see after 5 clusters the graph is reduced at constant pace so we can take number of clusters as 5.

b.	Evaluate  with  silhouette  score  or  other  scores  relevant  for  unsupervised  approaches (before applying clustering clean the data setif needed)

 

c.	Can you interpret the clustering result that you have visualized?

 




 

From the first graph we can clearly state that there can be only 5 clusters.





Task 3
Predicting the temperature using the weather details specified in the data set weather.csv containing 12 columns. 
Code:
 
 
 

1.	Apply some Exploratory Data Analysis to draw some insight from the data.
 
All the features and target label has been visualized with values on X axis and no of the records in the data set on Y Axis.
2.	Visualize the data and draw the model line
 
The top 3 correlated features in the data set with respect to the target label are Apparent Temperature, Wind Speed, and Wind Barring. The data of these 3 features is visualized with target label “temperature”.
3.	Evaluate the model and try to interpret the performance that you get

 

 

Two Models have trained for the following data set. First model with all the features and the second model with top 3 correlated features. R squared value and RMSE value has been calculated for both the models.
R squared value for the first model is 0.99
RMSE values for the first model is 0.89
R squared for the second model is 0.98 
RMSE values for the second model is 1.31












Task 4
In this task, it is been stated to apply the classification algorithm to the data set “spam.csv” and transform the text data into numerical data using TFIDF, COUNT VECTORIZER. 
Below is the source code for it.
Code:
 
 
 
First step is cleaning the text data and transforming the text data into numerical data as shown below. Unnamed columns are deleted, and numerical data is displayed. 
 

 

And the classification technique MultinomialNB is applied to calculate the accuracy score.
 

The Accuracy score using TFIDF technique is 95.87%
Whereas for Count Vectorizer technique, the accuracy score improved to 98.74%
 
Task 5
Pick any dataset online for the classification problem which includes both numeric and non-numeric features.
So here we have decided to use cars.csv data set which 8 columns and 261 rows. 
Code:
 
 
 

 
 

 


1.	Perform exploratory data analysis on the data set (it can be anything on your choice that gives insight about the dataset).

Top three correlated features are also printed.
Scatter plot is used to plot the data for each column or feature against the target column “brand”

 
 
 


 



 

 

Performed visualizations on features vs target label (brand) in the data set.  



2.	Apply the three classification algorithms Naïve Bayes, SVM and KNN on the chosen data set and report which classifier gives better result.

To apply the KNN classification we have to find the K value i.e. the number of clusters.
 
At K = 3 the value remains unchanged hence the number of cluster would be 3, with this now we can perform KNN classification algorithm.







 

 

 

Naive Bayes Accuracy Score:  0.7211538461538461
K-Neighbors Accuracy training Score:  0.8509615384615384
Support Vector Machines Accuracy Score:  0.7019230769230769
Among three classifiers, KNN gives the better result, which has got highest accuracy value.
















3.	Try SVM with linear and non-linear kernel and report which one gives better performance.

 

Support Vector Machines (Linear) score:  0.7548076923076923

Support Vector Machines (Non-Linear) score:  0.7019230769230769

SVM with Linear Kernel gives the more accurate result when compared with non-linear kernel.

