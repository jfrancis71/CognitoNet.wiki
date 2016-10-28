This was a simple idea to see whether some external knowledge could be used to help pretrain a network.

Specifically, nearly all of my photos are taken the "right way up". Would training to test for right way up involve learning features which have general usefulness for object recognition?

I used the faces database to train for right way up.

Then I initialised the network using this net and trained for face detection with the following results:

{0.0364832, 0.0246645, 0.0187132, 0.0146921, 0.013137}

Compare with original training program:

{0.044782, 0.0319299, 0.0266883, 0.0228798, 0.0197511, 0.0178646, \
0.0169857, 0.0165067, 0.0160546, 0.0156959, 0.015553}

It's not entirely conclusive, but suggests that training is faster with this preinitialised network. The preinitialised net has also beaten the unitialised net in final performance.

Note one of the real possible advantages of pretraining nets may be the ability to do better learning with fewer training examples, but as the training set size was the same in all experiments that wasn't really tested here.
