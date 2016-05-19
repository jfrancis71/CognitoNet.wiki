The procedure of attempting to gather a large scale dataset of tens of thousands of carefully localized traffic signs was considered too painful to contemplate. So the alternative was to use short sequences of video to generate the requisite level of data.

The typical process was to try and get 3 short video sequences (of about 1 second or so) from each "No Entry" traffic sign taken from different angles. About 100 of these were taken. The frames (within a video sequence) are not independent so this dataset is inferior to a dataset using completely independent images, however, it was the most practical solution.

To provide localization so that we can extract the patches just around the sign, I utilized some very advanced technology, consisting of a piece of cardboard with a hole in it, and a rubber band:

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Training/No%20Entry/camera.JPG)

The video should be aligned so that the traffic sign aligns and fills the hole in the cardboard.

The patches were all extracted from the movie sequences, some randomization to translation and scale was applied and the process was repeated. So one frame would actually give rise to two patches. The movie sequences were divided into a training and a validation set. The segregation of patches into training and validation was done at the movie level. So that for any validation patch no patches from that movie sequence will appear in the training set. Or to put it another way training patches and validation patches all come from different movies.

