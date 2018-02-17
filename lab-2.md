## Objective 
* Q1-Dictionaries concept - Objects are stored as key-value pairs and the result is obtained based on comparing the value.
* Q2-Stores the values in the list and uses the concepts of loops
* Q3-Utilizes the concepts of oops and inheritance 
* Q4-Uses Numpy library to produce a random vector and bincount and argmax methods to find the most frequent integer
## Features
* The code snippets are optimized with O(n) time complexity and doesn't affect the performance of the system even their is an increase in the size of user input. 
* Python libraries are imported like numpy and loop statements are used in code for efficient results.
* Usage of OOPS concepts like classes and inheritance
## Configuration
* Python 3.6.4
* Python IDE – Pycharm
* Numpy
## Consider a shop UMKC with a dictionary of all book items with their prices. Write a program to find the books from the dictionary in the range given by the us
* All the elements are stored as key-value pairs in the books variable 
* The range will be taken and that will be compared with the value pair and the matched key items will be appended as string

![](https://github.com/Pujitac95/Python/blob/master/lab2/documentation/1.PNG)
## With any given number n, In any mobile, there is contact list. Create a list of contacts
* Display contact by name 

![](https://github.com/Pujitac95/Python/blob/master/lab2/documentation/2a.PNG)

* Display contact by number 

![](https://github.com/Pujitac95/Python/blob/master/lab2/documentation/2b.PNG)

* Edit contact by name 

![](https://github.com/Pujitac95/Python/blob/master/lab2/documentation/2c.PNG)

## Write a python program to create any one of the following management systems.
### Library Management System
![](https://github.com/Pujitac95/Python/blob/master/lab2/documentation/3a.PNG)
![](https://github.com/Pujitac95/Python/blob/master/lab2/documentation/3b.PNG)

## Using Numpy create a random vector of size 15 having only Integers in the range 0 -20. Write a program to find the most frequent item/value in the vector list.
![](/4.PNG)

## Code Snippets 
### Source Code-1
`list1={"python":50, "web":30, "c":20, "java":40}
list2=[]
first=int(input("Please enter the start number: "))
last=int(input("Please enter the end number: "))
for key,value in list1.items():
    if value >= first and value <= last:
        list2.append(key)
output= ','.join(list2)
print("You can purchase these books (" + output + ")")`
### Source Code-2
`list1=[{"name": "Srinivas", "number": "816", "email": "srinivas@gmail.com"}]
while True:
    print("a) Display contact by name")
    print("b) Display contact by number")
    print("c) Edit contact by name")
    print("d) Exit")

    entry=str(input("Please enter your choice: "))
    if entry== 'a':
        i1=(input("Please enter the name: "))
        print(next(item for item in list1 if item["name"] == i1))
    elif entry== 'b':
        i2=(input("Please enter the number: "))
        print(next(item for item in list1 if item["number"] == i2))
    elif entry== 'c':
        i3=input("Please enter the contact name you want to edit: ")
        for item in list1:
            if item["name"]==i3:
                item["number"]=input("Please enter the new contact number: ")
        print(list1)
    elif entry== 'd':
        break`
## SourceCode-3
`class Person:
    def _init_(self,name,email):
        self.name = name
        self.email = email
    def display(self):
        print("Name: ", self.name)
        print("Email: ", self.email)
class Student(Person):
    StudentCount = 0
    def _init_(self,name,email,student_id):
        Person._init_(self,name,email)
        self.student_id = student_id
        Student.StudentCount +=1
    def displayCount(self):
        print("Total Students:", Student.StudentCount)
    def display(self):
        print("Student Details:")
        Person.display(self)
        print("Student Id: ",self.student_id)
class Librarian(Person):
    StudentCount = 0
    def _init_(self,name,email,employee_id):
        super()._init_(name,email)
        self.employee_id = employee_id
    def display(self):
        print("Employee Details:")
        Person.display(self)
        print("Employee Id: ",self.employee_id)
class Book():
    def _init_(self, bookname, author, book_id):
        self.book_name = bookname
        self.author = author
        self.book_id = book_id
    def display(self):
        print("Book Details")
        print("BookName: ", self.book_name)
        print("Author: ", self.author)
        print("BookID: ", self.book_id)
class BookCheckout(Student,Book):
    def _init_(self, name, email, student_id, bookname, author, book_id):
        Student._init_(self,name,email,student_id)
        Book._init_(self, bookname, author, book_id)
    def display(self):
        print("Book details: ")
        Student.display(self)
        Book.display(self)
sl= []
sl.append(Student('Srinivas', 'srinivas@gmail.com', 6547))
sl.append(Librarian('Sampath', 'sampath92@gmail.com', 6476))
sl.append(Book('Oracle', 'Srinivas', 3465))
sl.append(BookCheckout('BigData', 'Potluri', 2438, 'Economics', 'Sriram', 3132))
for obj, a in enumerate(sl):
    a.display()
    print("\n")
    if obj == len(sl)-1:
        a.displayCount()`
## SourceCode-4
`import numpy as np
r = np.random.randint(low=0,high=20,size=15)
print("The random vector is",r)
c = np.bincount(r)
print("Most frequent item in the list is",np.argmax(c))`

## Limitations
* We are not dealing with dynamic data in all the programs we have used static data which results in the degradation of the performance
* In second program we have used infinite loop which results in the high usage of space 

## Refrences
* https://docs.scipy.org/ * https://stackoverflow.com/ * https://wiki.python.org/moin/SortingListsOfDictionaries 