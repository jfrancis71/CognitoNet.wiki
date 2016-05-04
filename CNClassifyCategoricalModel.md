#Arguments

CNClassifyCategoricalModel[inputs,network,labels]

#Description
This returns a classification for each of the inputs according to the network specified. It assumes the output of the network is a 1 of K coding scheme and the result is the index of the category with the most likely probability.

This is typically applicable to a net whose final two layers are a fully connected layer with number of outputs equal to the number of categories, followed by the softmax function.

CNClassifyCategoricalModel[inputs,network,labels]

This accepts a list of labels where each label corresponds to a category.

#Example
    <<MNIST\\Data.m
    <<CNNeuralCore.m
    CNClassifyCategoricalModel[
       TestImages[[600 ;; 620]], CurrentModel, MNISTCategoryIndexToLabelMap]

{9, 6, 8, 6, 8, 5, 7, 8, 6, 0, 2, 4, 0, 2, 2, 3, 1, 9, 7, 5, 8}

    MNISTCategoryIndexToLabelMap

{0, 1, 2, 3, 4, 5, 6, 7, 8, 9}

Note the index shifting in this list, that is MNISTCategoryIndexToLabelMap\[\[3\]\] = 2. This because the 0 is the first category in the MNIST data set.