Name : Rajashekar Reddy Vemula     Class ID: 47

## Topics discussed : 
* Quick Review of Previous Topics and NNs 
* Convolutional Neural Networks (CNN)
* Hyperparameters of CNN
* Image classification with CNN

### Task 1)
Follow the instruction below and then report how the performance changed.(apply all at once)
* Convolutional input layer, 32 feature maps with a size of 3×3 and a rectifier activation function.
* Dropout layer at 20%.
* Convolutional layer, 32 feature maps with a size of 3×3 and a rectifier activation function.
* Max Pool layer with size 2×2.Convolutional layer, 64 feature maps with a size of 3×3 and a rectifier activation function.
* Dropout layer at 20%.
* Convolutional layer, 64 feature maps with a size of 3×3 and a rectifier activation function.
* Max Pool layer with size 2×2.
* Convolutional layer, 128feature maps with a size of 3×3 and a rectifier activation function.
* Dropout layer at 20%.
* Convolutional layer,128 feature maps with a size of 3×3 and a rectifier activation function.
* Max Pool layer with size 2×2.
* Flatten layer.Dropout layer at 20%.
* Fully connected layer with 1024units and a rectifier activation function.
* Dropout layerat 20%.
* Fully connected layer with 512units and a rectifier activation function.
* Dropoutlayer at 20%.
* Fully connected output layer with 10 units and a Softmax activation function
Did the performance change?

**Output :**

Without adding additional parameters 

![out1](https://github.com/vemula1802/Python-Deeplearning/blob/master/DL_ICP4/Documentation/out1_1.JPG) 


After adding additional parameters 
![out1](https://github.com/vemula1802/Python-Deeplearning/blob/master/DL_ICP4/Documentation/out1_2.JPG) 


Here we can from above two outputs there is an increase in the accuracy of the model. Change = (79.72 - 71.78) = 7.94%

### Task 2)
predict the first 4 image of the test data. Then, print the actual label for those 4 images (label means the probability associated with them) to check if the model predicted correctly or not

**Output :**

![out2](https://github.com/vemula1802/Python-Deeplearning/blob/master/DL_ICP4/Documentation/out2_1.JPG)

![out2](https://github.com/vemula1802/Python-Deeplearning/blob/master/DL_ICP4/Documentation/out2_2.JPG)

### Task 3)
Visualize Loss and Accuracy using the history object

**Output :**

![out3](https://github.com/vemula1802/Python-Deeplearning/blob/master/DL_ICP4/Documentation/out3_1.JPG)

![out3](https://github.com/vemula1802/Python-Deeplearning/blob/master/DL_ICP4/Documentation/out3_2.JPG)

[Video Link](https://www.youtube.com/watch?v=d1KByxkJgx0&feature=youtu.be)