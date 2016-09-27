Implementation of basic autoencoder.

Trained with learning rate .001 and no momentum.

    autoencoder = {
       Shared[layerB, layerW],
       Tied[outB]
    };

    CNRegressionLoss1D[ CurrentModel, tr ]

1.92078

or on a per pixel basis:

    Sqrt[1.92078/256]

0.0866201

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Training/Autoencoders/Basic/Filters.png)

It performs similarly to PCA, but hasn't learned any clear regular structure.
See Stacked Denoising Autoencoders: Learning useful representations in a deep network with a local denoising criterion.
Vincent, Larochelle et al, page 3387, figure 5, middle.