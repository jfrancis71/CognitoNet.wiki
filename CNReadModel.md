#Arguments

CNReadModel["file"]

#Description

This reads in a pretrained neural network from the file location. It uses the $CNModelDir environment variable to specify its location. The model is then placed in the CurrentModel variable.

TrainingHistory and ValidationHistory are set to a list of the outputs of the loss function at the end of each epoch. LearningRate is set to the learning rate that was used to train the model. These last three variables are useful if you are restarting a training session, or to simply view and gain insight into training length and performance.

#Example

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/RefCNReadExample1.png)

This is the training history for the FaceNet example. (There were approximately 200,000 examples, divided roughly equally between faces and distractors). On this scale this CognitoNet takes about 10 hours to process one epoch, this history shows 6 epochs of training, so the the training time for this networks was around 3 days.

It looks here as if validation has still not flattened out, so perhaps this network would benefit from some additional training.