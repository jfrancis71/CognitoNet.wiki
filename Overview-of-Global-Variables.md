#Overview
$CNModelDir - path to top of directory holding trained neural net models

$CNDataDir - path to top of directory holding training and/or testing data

Following are written to by CNRead. They are also updated by the training algorithms:
CurrentNet
TrainingHistory
ValidationHistory
LearningRate

Note that most of the functions take a network as a parameter, hence it is possible to have several networks concurrently.
As you CNRead the models in you would assign the CurrentNet to a specific variable name of your choosing, and then use that name to pass in to CNForwardPropogate. This is how the face and gender recognition networks coexist.

However, it is not possible to train multiple networks concurrently. Only one network can be trained in one Mathematica session.

#Example
TODO: Add example of the FaceNet training and validation histories.