**Introduction:**
Convolution neural network is an important concept in machine learning. Feed forward artificial neural networks that is used to analyse imagery visualization. It uses a multilayer perceptron design to require minimal pre-processing. Feed-forward neural networks is used to learn about the features and to classify data.
Recurrent neural network is similar to that of the CNN. RNN uses the internal state to process the sequence of the given inputs, which makes this applicable for connected handwriting recognition or speech recognition and for the tasks unsegmented.
Long short term memory are the building blocks of layers in RNN. RNN is composed of units of LSTM which is known as LSTM networks.

**Objective:**
The main objective of this assignment is to find out which ANN technique is best for the classification of the text provided.
Approach:
Here in this assignment I have used all three neural networks and try to evaluate the best way to classify the text. I have used the CNN first which uses the feed forward neural network, RNN where it gets input from the previous layer as well as from itself, whereas LSRM is a part of RNN.

**Datasets:**

The dataset used here is the IMDB dataset taken from the links provided in assignment 2. 
Parameters:
For CNN we used the parameters:
max_features = 5000
maxlen = 400
batch_size = 32
embedding_dims = 50
filters = 250
kernel_size = 3
hidden_dims = 250
epochs = 2

For RNN I used the parameters:
max_features = 25000
maxlen = 80
embedding_size = 128

# Convolution
kernel_size = 5
filters = 64
pool_size = 4

# LSTM
lstm_output_size = 70

# Training
batch_size = 32
epochs = 2

For LSTM I have used the parameters:
max_features = 20000
maxlen = 80  # cut texts after this number of words (among top max_features most common words)
batch_size = 32

**Evaluation & Discussion:**
Here in this section we are passing the dataset to all the NN and noting down the results.
We passed the dataset through CNN,RNN,LSTM.

CNN:

![](https://github.com/mohdszain/Deep-Learning/blob/master/Lab-3/Documentation/CNN.PNG)
![](https://github.com/mohdszain/Deep-Learning/blob/master/Lab-3/Documentation/CNN1.PNG)
![](https://github.com/mohdszain/Deep-Learning/blob/master/Lab-3/Documentation/CNN2.PNG)

RNN:

![](https://github.com/mohdszain/Deep-Learning/blob/master/Lab-3/Documentation/RNN.PNG)
![](https://github.com/mohdszain/Deep-Learning/blob/master/Lab-3/Documentation/RNN2.PNG)
![](https://github.com/mohdszain/Deep-Learning/blob/master/Lab-3/Documentation/RNN3.PNG)

LSTM:

![](https://github.com/mohdszain/Deep-Learning/blob/master/Lab-3/Documentation/LSTM.PNG)
![](https://github.com/mohdszain/Deep-Learning/blob/master/Lab-3/Documentation/LSTM2.PNG)
![](https://github.com/mohdszain/Deep-Learning/blob/master/Lab-3/Documentation/LSTM3.PNG)
![](https://github.com/mohdszain/Deep-Learning/blob/master/Lab-3/Documentation/LSTM4.PNG)

**Conclusion:**

In all the three neural networks the observations are almost same as the ETA is increasing the loss is decreasing and the accuracy is increasing. In CNN we have observed that there is less loss and more accuracy than the RNN and LSTM. So the best way for text classification is CNN. 
![](https://github.com/mohdszain/Deep-Learning/blob/master/Lab-3/Documentation/Result.png)