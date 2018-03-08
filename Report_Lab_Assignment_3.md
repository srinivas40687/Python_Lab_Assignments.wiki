
Welcome to the Python_Lab_Assignment_3 Wiki

Srinivas Potluri 16230589 Class ID : 42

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


Deployment & Limitations: 
"	In the first part of the assignment, we have written a program in Pycharm, performing linear discriminant analysis on the considered iris dataset.  The major limitation here is that we are performing the analysis by considering a small data set relative to the real time datasets. When the analysis is performed on large data sets, the results might vary considering the performance on the data set that is considered now. 
"	In the second part, we have written program to perform Support vector classification in this case. I have taken the case as mentioned in the question i.e., 20%test data and 80% training data. SVM classification is performed on both linear kernel and non-linear kernel i.e., rbf kernel. For the data set considered here, linear kernel based svm classification outperforms over the non-linear rbf kernel based svm classification. The main limitation might be the considered data set. Here we see that we have considered iris dataset which has four features like sepal length, width etc. In this case, where the features are constrained to a certain number, linear kernel might have outperformed in accuracy for svm classification. But it may vary during other data sets with larger amounts of data.
"	In the third part, we have written program to perform various operations using nltk package on the file taken as input. The input file consists of text data. From nltk package we import various functions to tokenize the data, lemmatize the tokens and then also to find bigrams from the lemmatized data and perform a counter operation to find the frequency of each bigram. After that we check for the top 5 bigrams and return the sentences that contain them. I personally don't see limitation on this program. One limitation might be the size of the text file. If the text file is of large size, say 20gb, it might create a computational challenge to the system due to it unnatural size of enormous data.
"	In the fourth part, we are intended to perform K-means clustering on the considered dataset. We perform K-means clustering with different cluster sizes, say 1 and 50. And then note the various changes that occur when the number of clusters change. We find a great change in accuracy in both the cases of different number of clusters. Accuracy changes drastically here when the number of clusters change. But it doesn't apply to every data set. As this performance is confined to this dataset. This might be a limitation. When the dataset changes, we cannot guarantee the same variance in the accuracy when we consider such number of clusters. 






References:
"	scikitlearn.org/stable/modules/generated/sklearn.svm.SVC.html
"	https://scikit-learn.org/0.16/modules/generated/sklearn.lda.LDA.html
"	http://scikit-learn.org/stable/modules/generated/sklearn.cluster.KMeans.html
"	https://stackoverflow.com/questions/19145332/nltk-counting-frequency-of-bigram

