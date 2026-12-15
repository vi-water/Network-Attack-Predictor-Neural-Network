# Network-Attack-Predictor-Neural-Network
A neural network built to classify potential network attacks based off of packet header information. In this notebook you will find 3 renditions of the model training with varying results. 

The Dataset:
https://huggingface.co/datasets/rdpahalavan/network-packet-flow-header-payload

The Neural Network:
Inputs from 12 dimensions for the 11 header fields and 1 for the payload field, outputs 24 dimensions for the 24 types of network attacks in the dataset. 
Uses 4 linear hidden layers and 1 dropout layer. The hidden layer dimensions is set to 32 but a higher amount would work better. As long as it is above 24 it will work decently well.
The Sigmoid layer is commented out because CrossEntropy already does it's own Sigmoid function, so doubling it diminishes our results.
Uses ReLU activation

The Model:
Uses CrossEntropyLoss and Adaptive Movement optimizer for the stochastic descent.
There are three renditions, the first being the simplest, the second adding mini-batch, the third adding feature scaling.
This model tracks Recall because its weighted more on false negatives. We can always resend a network packet, letting an attack through is worse. 

Summary Statistics:
A part of the final statistics counts at the end of the notebook was written by AI, mostly just formatting.
A few things are displayed, the relevant ones are the list of attack types sorted by recall values, the confusion matrix
