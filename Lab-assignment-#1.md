**Team #5**

_Name: Saitejaswi Koppuravuri_

_Class ID: 16_

_Name: Kartheek Katta_

_Class ID: 12_

_Name: Aanchal Tiwari_

_Class ID: 38_

**Objective:**

The main objective of this lab tutorial is to get the basic understanding of python and some concepts of machine learning algorithms i.e., classification algorithms like SVM, Naive Bayes, K-Nearest Neighbors, Regression algorithms like multiple linear regression, Clustering techniques like KMeans Clustering, along with their corresponding metrics. 

**Technologies/IDE's used:**

* Python 3.7
* Pycharm IDE

**Libraries used:**

* Numpy
* Pandas
* Scikit learn library

**Workflow:**

The workflow of the any machine learning algorithm in this lab assignment is as follows:

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_1/Documentation/Workflow.PNG)

* As per the workflow, initially, a dataset is taken, pre-processing on the dataset like calculating the null values, replacing the obtained null values, correlation in between features are performed. 
* Next step is splitting the whole dataset into two different parts namely training and testing, where the model is trained based on the trained dataset and it is being validated on the test data.
* Now, the model is being fit, and corresponding metrics are calculated. 

**Program 1:**

_Suppose you have a list of tuples as follows:_

[( ‘John’, (‘Physics’, 80)) , (‘ Daniel’, (‘Science’, 90)), (‘John’, (‘Science’, 95)), (‘Mark’,(‘Maths’, 100)), (‘Daniel’, (’History’, 75)), (‘Mark’, (‘Social’, 95))]

_Create a dictionary with keys as names and values as list of (subjects, marks)in sorted order._

{John : [(‘Physics’, 80), (‘Science’, 95)]Daniel : [ (’History’, 75), (‘Science’, 90)]Mark : [ (‘Maths’, 100), (‘Social’, 95)]}

**Python code:**

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_1/Documentation/Program1_code.PNG)

* Initially, the given data in the form of tuples is taken into a list and initializing an empty dictionary.
* Now, iterating through the list adding the items into the dictionary in the desired way and finally printing the dictionary.

**Output:**

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_1/Documentation/Program1_output.PNG)

**Program 2:**

_Given a string, find the longest substrings without repeating characters along with the length as a tuple Input:_ 

"pwwkew"  Output: (wke,3), (kew,3)

**Python code:**

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_1/Documentation/Program2_code.PNG)

* Initially, create a temp string where we store all the non-repeating characters.
* Now, iterate through the length of the input and check whether the particular character is in the temp and if not add that character.
* And finally print the longest substrings.

**Output:**

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_1/Documentation/Program2_output.PNG)

**Program 3:**

_Write a python program to create any one of the following management systems._

_1. Airline Booking Reservation System (e.g. classes Flight, Person, Employee, Passenger etc.)_

_2. Library Management System(e.g: Student, Book, Faculty, Department etc.)_

* I have created the Library management system, which has 5 different classes namely Person, Student, Librarian, Book, Borrow_book. 
* Person is the main class and the classes Student and Librarian have inherited (single inheritance) the Person class.
* Borrow_Book class implements multiple inheritance with base class Student, Book.
* Declared private data member StudentCount in student class to count number of student objects created.
* Used super call in class Librarian to initialize Person class object.
* Used a private member __numBooks for keeping the track of books.

**Python code:**

The main class(Person class) is as follows:

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_1/Documentation/Program3_code1.PNG)

Concept of inheritance by Student class:

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_1/Documentation/Program3_code2.PNG)

Super call in the librarian Class:

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_1/Documentation/Program3_code3.PNG)

Creating a private number:

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_1/Documentation/Program3_code4.PNG)

Multiple inheritance concept for Borrow_book class:

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_1/Documentation/Program3_code5.PNG)

Creating instances:

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_1/Documentation/Program3_code6.PNG)

**Output:**

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_1/Documentation/Program3_output.PNG)

**Program 4:**

_Create Multiple Regression by choosing a dataset of your choice (again before evaluating, clean the data set with the EDA learned in the class). Evaluate the model using RMSE and R2 and also report if you saw any improvement before and after the EDA._

**Dataset:** Car Evaluation Data Set from UC Irvine Machine Learning Repository

**Dataset Link:** [http://archive.ics.uci.edu/ml/datasets/Car+Evaluation ](http://archive.ics.uci.edu/ml/datasets/Car+Evaluation )

**Features:** 
 
> buying    -  v-high, high, med, low

> maint     -  v-high, high, med, low

> doors     -  2, 3, 4, 5-more

> persons   -  2, 4, more

> lug_boot  -   small, med, big

> safety    -   low, med, high

**Target variable:**

> class values - unacc, acc, good, vgood

**Python code:**

Importing the necessary libraries:

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_1/Documentation/Program4_code1.PNG)

Creating the features and the target:

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_1/Documentation/Program4_code2.PNG)

Correlating the features:

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_1/Documentation/Program4_code4.PNG)
