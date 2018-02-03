Welcome to the Python_Lab_Assignments wiki

                                                                      
 Srinivas Potluri
 16230589
 Class ID : 42


Table of Contents
1.1)	Objective
1.2)	Features
1.3)	Configuration
1.4)	Input/Output 
1.5)	Implementation
1.6)	Deployment
1.7)	Limitations
1.8)	References





1.1 – Objective:

The following are the objectives of this assignment
•	Write a python program which performs the validation of a user given password.
•	Write a python program in order a find the middle word, longest word and to reverse the words in a user given sentence of words.
•	Write a python program in order to find the triplets whose sum is zero in a given array of numbers.
•	Write a python program in order to identify the students who are common and not common in two classes from lists of students.


1.2 – Features:

In Python we can concentrate majorly on solution rather than the syntax as it is having very simple syntax. Python is an Open Source Software which makes it easy to modify. Python can be used on Linux, Windows, Mac and so on. In python there will be no separate compilation and execution steps as it is an interpreted language 




1.3 – Configuration:

The following are the configurations of the system that we are using to perform the following objective using Python and Pycharm.

Processor : 2.7 GHz Intel Core i5
System Memory : 8 GB 1867 MHz DDR3

We are using Python 3.6 and the PyCharm editor 2017.3.3

1.4 – Input/Output:
![](https://github.com/srinivas40687/Python_Lab_Assignments/blob/master/Lab1/Documentation/Password_Validation.png)
![](https://github.com/srinivas40687/Python_Lab_Assignments/blob/master/Lab1/Documentation/PaswordValid_Output.png)
![](https://github.com/srinivas40687/Python_Lab_Assignments/blob/master/Lab1/Documentation/Words.png)
![](https://github.com/srinivas40687/Python_Lab_Assignments/blob/master/Lab1/Documentation/Words_Output.png)
![](https://github.com/srinivas40687/Python_Lab_Assignments/blob/master/Lab1/Documentation/Triplets.png)
![](https://github.com/srinivas40687/Python_Lab_Assignments/blob/master/Lab1/Documentation/Triplets_Output.png)
![](https://github.com/srinivas40687/Python_Lab_Assignments/blob/master/Lab1/Documentation/StudentsList.png)
![](https://github.com/srinivas40687/Python_Lab_Assignments/blob/master/Lab1/Documentation/Words_Output.png)


1.5 – Implementation:

      Program-1:
           In this program we used a “WHILE” loop and “IF” functions in order to validate a user entered password. Initially we used a Array named SpecialSym which has a pre-defined symbols. Then we take the input from the user and the While loop starts now which is having the validation functions inside it. 
 ![](https://github.com/srinivas40687/Python_Lab_Assignments/blob/master/Lab1/Documentation/Pwd_Valid_snippet.png)


The first if function has the logic to check whether the password is having more than 6 characters. If Yes, enters into next if statement which is having the logic to check whether the password doesn’t exceed 16 charectars length. If Yes, enters into next if statement consisting of logic to find whether the password consists of at least one numeric value. If Yes, enters into next if statement having the logic to check the password consisting of at least one Uppercase letter. If Yes, enters next if condition having logic to check the password having at least one lowercase letter. If Yes, enter into next condition statement which checks whether the password is having any of the pre-defined symbols in the above defined array. If the password satisfies all the If statements then it prints out “You entered a valid password”. If the password doesn’t satisfy any of the if conditions above then it shows the respective warnings and until the user enters a valid password the loop goes on running. When the user enters the valid password the loop breaks. 

Result:
![](https://github.com/srinivas40687/Python_Lab_Assignments/blob/master/Lab1/Documentation/PaswordValid_Output.png)

Program-2:
      In this program initially the user enters the Sentence of words using which we need to perform the below tasks. The Sentence of words is split using the Space and we will find the length of the sentence
    Find Middle Word
         We use couple of IF statements in order to find the Middle word. The first if statement checks if remainder is equal to zero when we divide the length of the sentence by 2. If Yes, then it shows two middle words which are the “Quotient-1 and Quotient”. If No, then it goes to another If statement where it checks if remainder is 
![](https://github.com/srinivas40687/Python_Lab_Assignments/blob/master/Lab1/Documentation/Words_Snippet1.png)

equal to 1 when we divide the length of the sentence by 2 and then it shows the middle word as the “ Quotient” when we divide the “length of the sentence – 1 “ by 2.

Find Longest Word
         We use a FOR loop, initially we define the longest word as null then we take each word in the sentence and compares it with the longest word using a IF loop.
![](https://github.com/srinivas40687/Python_Lab_Assignments/blob/master/Lab1/Documentation/Words_snippet2.png) 

If the length of the word is greater than the longest word then the longest word is updates with the present word. This continues until all the words in the sentence are finished comparing.
If the length of the word is not greater than the longest word then the longest word is not updated and remains with the same old word.



Reverse the words
         We take each word in the sentence at a time 
![](https://github.com/srinivas40687/Python_Lab_Assignments/blob/master/Lab1/Documentation/Words_Snippet3.png)

and reverse the word using the pre-defined function “word[::-1]” and joins all the words that are reversed one by one using “.join” command and makes it a new sentence.
RESULT
![](https://github.com/srinivas40687/Python_Lab_Assignments/blob/master/Lab1/Documentation/Words_Output.png)


PROGRAM-#3
        Initially we define a array of numbers in which we need to find the triplets. We use three for loops in order to find three numbers. We will find the size of the array and in the first loop we will take the number “i” in the range of “0 to size-2” and in the second loop we will consider the second number “j” in the range of “i+1 to size-1” then in the next loop consider the third number “k” in the range of “i+3 to size”.
![](https://github.com/srinivas40687/Python_Lab_Assignments/blob/master/Lab1/Documentation/Triplets_Snippet.png)

Then we will add these three numbers in order to get the sum ZERO. This repeats until all the numbers in the array are finished. If we obtain a sum for any of the three numbers those are considered as triplets. If we doesn’t obtain the sum as zero at any point then it shows that there are no triplets in the array of numbers.
RESULT
![](https://github.com/srinivas40687/Python_Lab_Assignments/blob/master/Lab1/Documentation/Triplets_Snippet1.png)


PROBLEM - #4
        In this initially we will take two lists contains names of students. The List-1 contains the name of students attending the python class and the List-2 contains the name of students attending Web_Application Class.
In order to find the students who are attending both the classes we use a FOR loop in which we take one student at a time from the List-1 and checks if the same student is present in the List-2 using an IF condition. If Yes, that means the student is attending both the classes.
![](https://github.com/srinivas40687/Python_Lab_Assignments/blob/master/Lab1/Documentation/Students_Snippet1.png)

In order to find the students who are not common in both the classes we use two different for loops. In the first loop we take one student at a time from the List-1 and checks if the same student is present in the List-2 using an IF condition. If Yes,  that means the student is attending only one among both the classes. 
![](https://github.com/srinivas40687/Python_Lab_Assignments/blob/master/Lab1/Documentation/Students_Snippet2.png)
In the second loop we take one student at a time from the List-2 and checks if the same student is present in the List-1 using an IF condition. If Yes, that means the student is attending only one among both the classes.

RESULT
![](https://github.com/srinivas40687/Python_Lab_Assignments/blob/master/Lab1/Documentation/StudentsList_Output.png)

1.6 – Deployment:
   Each program in the package is deployed separately in python. The programs are deployed in Pycharm Editor using python 3.6 


1.7 – Limitations:
          The programs follow all the rules that are required to run in the python.

1.8 – References:
•	www.stackoverflow.com
•	www.tutorialspoint.com
•	www.python.org


GitHub Link : https://github.com/srinivas40687/Python_Lab_Assignments



