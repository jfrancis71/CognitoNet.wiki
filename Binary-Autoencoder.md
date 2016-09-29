    autoencoder={
       Shared[layerB,layerW],Logistic,
       Tied[outB],Logistic
       };

This model assumes binary inputs and binary features. There is an analogy with RBM's.

Cross entropy loss is 134.

Sqrt[Total[diff^2, 3]/(256*10000)]

0.128008

Note this is higher than either PCA or the linear autoencoder. Perhaps this is not surprising given that we are optimising different criteria.

Trained with learning rate .001 and no momentum. Loss function is cross entropy.

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Training/Autoencoders/Binary/Filters.png)

For interest let's try that, but allowing for 64 hidden units instead:

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Training/Autoencoders/Binary/Filters64.png)


Reference:

Exploring Strategies for Training Deep Neural Networks, Larochelle et al. See figure 7.
