    {CNForwardPropogate[ validationSet[[1 ;; 12, 1]], model ], 
       Map[Show[#, ImageSize -> 100] &, 
       validationSet[[1 ;; 12, 1]]]} // MatrixForm

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Training/DogNet/DogNet Training Examples.png)


    CNCrossEntropyLoss[ model, validationSet]

0.452163

    Total[Abs[
       UnitStep[
       CNForwardPropogate[ validationSet[[All, 1]], model] - 0.5] - 
       validationSet[[All, 2]]]]/Length[validationSet] // N

0.225

So, above number is the error rate.