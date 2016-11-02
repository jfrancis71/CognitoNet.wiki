![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Experimentation/PGM/ObjectRec.jpg)

[Ref:J Malik et al](https://people.eecs.berkeley.edu/~rbg/papers/cvpr15/dpdpm.pdf)

Just some general personal thoughts on PGM
I'm not particularly convinced by the PGM interpretation on CNN's. Why? Power derives from statistical independence assumptions in PGM's. This may take you quite some way, but it seems to me for truly excellent results, it's hard to see simple indepdendence decompositions, particularly as you go down to the pixel level. Presumably really great feature representations will overlap to some extent and then the independence assumption breaks down.