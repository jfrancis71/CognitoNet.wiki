#Arguments
CNDescription[network]

CNDescription[network,input]


#Description
CNDescription[network]

Returns a description of network

CNDescription[network,input]

Note only one input is required for this function. It returns a description of the network, and it also describes the number of neurons in each layer. The specific values in the input are not important. The function uses the shape of the input to determine the instantiated structure of the neural network.

#Examples

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/RefCNDescriptionExample1.png)


Here, we are additionally giving the function an input example. It can use this input example to work out the number
of neurons in each layer.

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/RefCNDescriptionExample2.png)