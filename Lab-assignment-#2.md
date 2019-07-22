**Team #5**

_Name: Saitejaswi Koppuravuri_

_Class ID: 16_

_Name: Kartheek Katta_

_Class ID: 12_

_Name: Aanchal Tiwari_

_Class ID: 38_

**Objective:**

The main objective of this lab tutorial is a walk through of  basics of deep learning, how to create a neural network, how tensorflow helps in plotting the loss and accuracy of the model, various hyper parameters required for the model, how changing the hyper parameters affect the model accuracy.

**Technologies/IDE's used:**

* Python 3.7
* Pycharm IDE

**Libraries used:**

* Numpy
* Pandas
* Keras library

**Workflow:**

The workflow of the any machine learning algorithm in this lab assignment is as follows:

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_1/Documentation/Workflow.PNG)

* As per the workflow, initially, a dataset is taken, pre-processing on the dataset like calculating the null values, replacing the obtained null values, correlation in between features are performed. 
* Next step is splitting the whole dataset into two different parts namely training and testing, where the model is trained based on the trained dataset and it is being validated on the test data.
* Now, the model is being fit, and corresponding metrics are calculated. 

**Program 1:**

_Implement the Linear Regression with any data set of your choice except the datasets being discussed in the class or source code_.

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Program1_code1.PNG)

Initially, the data is loaded is into pandas dataframe, using label encoder, converting all the non-numerical data into numerical data. In this step pre-processing of data is being done.

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Program1_code2.PNG)

Splitting the data using the train_test_split for validation and training data.

_Plot the loss and then change the below parameter and report your view how the result changes in each case_
 
_a.learning rate_

_b.batch size_

_c.optimizer_

_d.activation function_

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Program1_code3.PNG)

The above are the two models where I have changed the hyper parameters. using the hyper parameters now, just fit the model as follows.

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Program1_code4.PNG)

_Show the graph in TensorBoard_

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Program1_code6.PNG)

Adding this part of code activates the tensorboard and corresponding plots are obtained.

**Results:**

Here are the results obtained:

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Program1_output1.PNG)
![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Program1_output2.PNG)
![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Program1_output4.PNG)
![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Program1_output5.PNG)

**Accuracy obtained:**

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Program1_output3.PNG)

After changing the Hyper parameters:

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Program1_output6.PNG)
![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Program1_output7.PNG)
![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Program1_output8.PNG)

**Program 2:**

_Implement Logistic Regression with any data set of your choice._

_a. Show the graph in TensorBoard_

_b. Show the Loss in TensorBoard_

_c. use score=model.evaluate(x_text,y_test)and then print(‘test accuracy’, score[1])to print the accuracy_

_d. Change three hyperparameter and report how the accuracy changes_

To complete this question, the workflow is same as the above question, pre-processing the data, converting non-numerical data into numerical data, fitting the model, evaluating the scores.

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Program2_code1.PNG)

Training and test data:

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Program2_code2.PNG)

Fitting the model:

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Program2_code3.PNG)

Change of Hyper parameters:

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Program2_code4.PNG)

Fitting the model and evaluating scores:

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Program2_code5.PNG)

Tensorflow:

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Program2_code6.PNG)

**Results:**

Here are the results of the above model.

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Program2_output1.PNG)![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Program2_output2.PNG)![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Program2_output4.PNG)![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Program2_output5.PNG)

**Accuracy: **

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Program2_output3.PNG)

Results obtained after the change of Hyper parameters:

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Program2_output6.PNG)
![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Program2_output7.PNG)
![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Program2_output8.PNG)

**Program 3:**

_Implement the text classification with CNN model on Spam text classification dataset or Reuters dataset._

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Program3_code1.PNG)

Spam dataset  have two columns namely Category and Message where Category is of two different classes, Ham or Spam and message is the message.

**Converting non-numerical data into numerical data**

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Program3_code2.PNG)

**Necessary Steps for a CNN model:**

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Program3_code3.PNG)

**CNN Model:**

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Program3_code4.PNG)

****Results:****

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Program3_output1.PNG)

**Program 4:**

 _Implement the text classification with LSTM modelon Spam text classification dataset or Reuters dataset._

Same as the above model but just changing the model to LSTM.

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Program4_code1.PNG)

**Results:**

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Program4_output1.PNG)

**Program 5:**

_Compare the results of CNN and LSTM models, for the text classification and describe, which model is best for the text classification based on your results._

CNN Model proved to be more efficient

* RNN model gave 0.9675 accuracy
* CNN model gave 0.9987 accuracy

**Reason**

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Reason.PNG)

**Program 6:**

_Implement the image classification with CNN model, with a new dataset which is not used in the class._

**Preparing the train and test data:**

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Program6_code1.PNG)

**Creating the network model:**

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Program6_code2.PNG)

**Fitting the model and accuracy:**

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Program6_code3.PNG)

**Tensorflow:**

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Program6_code4.PNG)

**Results:**

Here are the results obtained:

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Program6_output1.PNG)![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Program6_output2.PNG)![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Program6_output4.PNG)![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Program6_output5.PNG)


Accuracy:

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Program6_output3.PNG)

**References:**

[https://www.quora.com/Which-is-better-for-text-classification-CNN-or-RNN-Which-areas-of-NLP-do-they-better-suit-to](https://www.quora.com/Which-is-better-for-text-classification-CNN-or-RNN-Which-areas-of-NLP-do-they-better-suit-to)

[Video](https://drive.google.com/open?id=1Rg-wjUz_FrUILjDMhn_tbP3s5neFm9yU)