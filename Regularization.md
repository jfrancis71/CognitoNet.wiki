Package supports L1W and L2W regularization, the W refers to regularizing on the weights.

Motivations for sparsification:

* Regularisation (accuracy performance)
* Interpretability
* Run time efficiency (speed)


Both L1W and L2W encourage smaller weights to be used. They arise as a result of modelling a Laplace and Gaussian prior over the weights respectively.

The L2W encourage weights to be distributed, whereas the L1W regularizer has no such preference.

These regularizes basically model a move from maximum likelihood models to maximum a priori (MAP) models.

In practice I wonder whether sensible values of the regularizers would need extremely long training runs to be useful, as presumably a sensible value for a regularizer is 1/(training set size).

L1A regularizer is possible. Presumably this just linearises network? Activity can always be reduced by reducing weights and boosting on outgoing weights. This reduces non linearity. Not very interesting behaviour. Sparsity in itself could be interesting.


Discussion on above by Yoshua Bengio:

[Discussion paper on regularizers etc](https://arxiv.org/pdf/1206.5533.pdf)


A decorrelation regularizer on the activities could be interesting. Pros are if future layers are decorreclated then presumably the mutual information is lower, suggesting a better representation, potentially making classification tasks easier. On the other had perhaps certain neural activity could be correlated as a result of seperate parts components all being correlated as a function of there being a single underlying object. In which case the correlation is desirable as seperate pieces of knowledge are combining into a single assesment.


Discussion by Cogswell et al:

[Discussion paper on decorrelation as a regularizer](https://arxiv.org/pdf/1511.06068.pdf)


Experimental Results on the Traffic sign problem:

L1W .0005 minimum validation error .0113 No underfitting, but has not improved validation error.
L1W.005 will set all weights to zero.

