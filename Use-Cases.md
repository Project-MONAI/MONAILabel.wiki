## MONAI-label use-cases

MONAI-label has mainly three use cases:


- **Cold-start annotation:** The user can annotate a dataset from scratch using basic viewer capabilities (i.e. brushes, DeepGrow)

![Cold Start](https://github.com/Project-MONAI/MONAILabel/blob/main/docs/images/DeepEdit%20-%20Cold%20Start.png)

- **Interactive label editing or modification:** The user can modify or edit annotations created by an automatic model.

![Pretrained DeepEdit available](https://github.com/Project-MONAI/MONAILabel/blob/main/docs/images/DeeEditPretrainedTaskSpecific.png)

- **Model quality improvement:** This is designed to take advantage of an expert budget (i.e. 5 hours per week of a radiologist) to improve the quality of a segmentation model. For this, there are several active learning techniques and base learner models that allow this to happen.

## **DeepGrow App Based Use Case to Speed up Annotation Time:** 

The below table shows how the annotation time at the user's end can be reduced as more and more volumes are annotated. As the user trains on the data that they have annotated, the total time taken at user's end to annotate a 3D volume reduces. The Spleen dataset from [medical segmentation decathlon](http://medicaldecathlon.com/) was used for this experiment. A similar MONAI Label DeepGrow app can be found [here](https://github.com/Project-MONAI/MONAILabel/tree/main/sample-apps/deepgrow_spleen).

![Pretrained DeepGrow Spleen available](https://github.com/Project-MONAI/MONAILabel/blob/main/docs/images/deepgrow_spleen_testing.png)

## **DeepEdit App-Based Use Case**

### [Left Atrium App](https://github.com/Project-MONAI/MONAILabel/tree/main/sample-apps/deepedit_left_atrium)

The following analysis shows how the annotation time can be significantly reduced when using MONAI Label Apps based on DeepEdit paradigm. The assumptions/conditions made on this analysis are:

- We used the Heart MSD dataset (http://medicaldecathlon.com/). Four images for validation and 16 for training were used to obtain this validation plot.
- A skilled user takes 10 minutes to manually segment the left atrium in cardiac MR image
- One epoch using 2 images took aprox. 30 seconds. Adding an image makes the epoch take 10 more seconds

![DeepEdit - Left Atrium](https://github.com/Project-MONAI/MONAILabel/blob/main/docs/images/validation_left_atrium.png)

### [Spleen App](https://github.com/Project-MONAI/MONAILabel/tree/main/sample-apps/deepedit_spleen)

Assumptions/conditions made on this analysis are:

- We used the Spleen MSD dataset (http://medicaldecathlon.com/). Six images for validation and 35 for training were used to obtain this validation plot.
- A skilled user takes 10 minutes to manually segment the left atrium in cardiac MR image
- One epoch using 2 images took aprox. 50 seconds. Adding an image makes the epoch take 10 more seconds

![DeepEdit - Spleen](https://github.com/Project-MONAI/MONAILabel/blob/main/docs/images/validation_spleen.png)