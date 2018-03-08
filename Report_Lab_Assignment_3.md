Objective:
Perform various operations using machine learning mechanisms.
"	Problem 1: To perform linear discriminant analysis on the dataset of our choice
"	Problem 2: To implement SVM classification with linear and Rbf kernel.
"	Problem 3: To tokenize, lemmatize content from an input file and to find top five bigrams from them and also find the sentences that contain the top 5 bigrams.
"	Problem 4: Analysis over K-nearest neighbours algorithm.

Features:
In this assignment we access both python inbuilt features and by installing required packages
1.	Access scikit learn to import linear discriminant analysis package to generate the model
2.	Access scikit learn package to fit svm classifier 
3.	Access nltk package to perform various operations like tokenization, lemmatization, generating bigrams.
4.	Access sklearn to perform K means nearest algorithm analysiss.
Configuration:
Software used: Python 3.4
IDE: PyCharm


Input / Output:
1.	Program for performing linear discriminant analysis on the Data set we choose:
![](https://github.com/srinivas40687/Python_Lab_Assignments/blob/master/Lab_3/Documentation/1.png)

Output:
![](https://github.com/srinivas40687/Python_Lab_Assignments/blob/master/Lab_3/Documentation/Output_Lab3_1.png)

2.
![](https://github.com/srinivas40687/Python_Lab_Assignments/blob/master/Lab_3/Documentation/2.png)

Output:
![](https://github.com/srinivas40687/Python_Lab_Assignments/blob/master/Lab_3/Documentation/Output_Lab3_2.png)


3.
![](https://github.com/srinivas40687/Python_Lab_Assignments/blob/master/Lab_3/Documentation/3_a.png)
![](https://github.com/srinivas40687/Python_Lab_Assignments/blob/master/Lab_3/Documentation/3_b.png)
![](https://github.com/srinivas40687/Python_Lab_Assignments/blob/master/Lab_3/Documentation/3_c.png)

Output:
![](https://github.com/srinivas40687/Python_Lab_Assignments/blob/master/Lab_3/Documentation/Output_Lab3_3.png)

4.
![](https://github.com/srinivas40687/Python_Lab_Assignments/blob/master/Lab_3/Documentation/4.png)

Output:
![](https://github.com/srinivas40687/Python_Lab_Assignments/blob/master/Lab_3/Documentation/Output_Lab3_4.png)


Result:

![](https://github.com/srinivas40687/Python_Lab_Assignments/blob/master/Lab_3/Documentation/1.png)

1. Analysis over LDA and Logistic regression:
When we consider both the cases of logistic regression and Linear discriminant analysis, as both of them are through the linear_model. Both have similarities, but the actual difference gives when we perform the bit and the way we access the parameters. Logistic regression is preferred over LDA as it is very much robust in nature. But in the case, when we have all the requirements to perform classification LDA performs better over Logistic regression.
![](https://github.com/srinivas40687/Python_Lab_Assignments/blob/master/Lab_3/Documentation/Output_Lab3_1.png)


2.
![](https://github.com/srinivas40687/Python_Lab_Assignments/blob/master/Lab_3/Documentation/2.png)

Analysis over rbf and liner kernel accuracies:
The accuracy of SVM classification over linear kernel:
The accuracy of SVM classification over RBF kernel:
From the data above, it suggests that linear kernel is better suitable than rbf kernel to predict the data model for the iris data set. But we may not confirm the same for the other data sets. In general we know that, when the features are more, linear kernel outperforms over rbf kernel as there is no need of high dimensional space to predict the features. But this doesn't mean that it becomes true in all the cases as a properly tuned rbf kernel can never outperform linear kernel as well. 
![](https://github.com/srinivas40687/Python_Lab_Assignments/blob/master/Lab_3/Documentation/Output_Lab3_2.png)


3.
Here in this program, we use various parts of nltk package to perform operations on the input file. For example, we use nltk.tokenize to perform tokeinization of words. In the same way, perform lemmatization and then generate bigrams from the lemmatized words. Then we find out the most common top 5 bigrams from them and compare with every sentence of the output file and then print out the sentences that contain the top five bigrams.



4.
![](https://github.com/srinivas40687/Python_Lab_Assignments/blob/master/Lab_3/Documentation/4.png)

Name itself suggests what k-means is. Data at n points is clustered in k clusters, in which each of the data item belongs to the cluster with the nearest mean. Here we have considered different number of clusters to check on the accuracy. Firstly, we considered 1 cluster and later we considered 50 clusters and performed k-means clustering to verify the performance of accuracy. 

![](https://github.com/srinivas40687/Python_Lab_Assignments/blob/master/Lab_3/Documentation/Output_Lab3_4.png)
