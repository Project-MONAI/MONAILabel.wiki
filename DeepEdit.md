## What is a DeepEdit based App?

DeepEdit is an algorithm that combines the power of two models in one single architecture. It allows the user to perform inference, as a standard segmentation method,  and also to interactively segment part of an image using clicks. DeepEdit aims to facilitate the user experience and to facilitate the development of new active learning techniques. 

### Training schema:

![DeepEdit Schema for Training](https://github.com/Project-MONAI/MONAILabel/blob/main/docs/images/deepEdit_training.png)

### Inference schema:

![DeepEdit Schema for Testing](https://github.com/Project-MONAI/MONAILabel/blob/main/docs/images/DeepEdit_testing.png)


## Performance examples for left atrium and spleen DeepEdit App:

### [Left Atrium App](https://github.com/Project-MONAI/MONAILabel/tree/main/sample-apps/deepedit_left_atrium):

Assumptions/conditions made to create this plot:

- We used the Heart MSD dataset (http://medicaldecathlon.com/). Four images for validation and 16 for training were used to obtain this validation plot.
- A skilled user takes 10 minutes to manually segment the left atrium in cardiac MR image
- One epoch using 2 images took aprox. 30 seconds. Adding an image makes the epoch take 10 more seconds

![DeepEdit - Left Atrium](https://github.com/Project-MONAI/MONAILabel/blob/main/docs/images/validation_left_atrium.png)

### [Spleen App](https://github.com/Project-MONAI/MONAILabel/tree/main/sample-apps/deepedit_spleen):

Assumptions/conditions made to create this plot:

- We used the Spleen MSD dataset (http://medicaldecathlon.com/). Six images for validation and 35 for training were used to obtain this validation plot.
- A skilled user takes 10 minutes to manually segment the left atrium in cardiac MR image
- One epoch using 2 images took aprox. 50 seconds. Adding an image makes the epoch take 10 more seconds

![DeepEdit - Spleen](https://github.com/Project-MONAI/MONAILabel/blob/main/docs/images/validation_spleen.png)