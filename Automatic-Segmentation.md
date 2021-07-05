This MONAI Label App is based on a non-interactive model such as the standard UNet architecture. It has the same structure as the DeepGrow and DeepEdit. The most important difference between this type of Apps and the interactive ones is that it doesn't simulate clicks

## Data preparation




# Multiple label Segmentation

In order to create a multiple label segmentation App, users can start by cloning [heart ventricle segmentation](https://github.com/Project-MONAI/MONAILabel/tree/main/sample-apps/segmentation_whole_heart) App. Then, change in both the YAML file and the infer file the label names. Subsequently, change the ROI size, spacing, number of labels in the [train_post_processing](https://github.com/Project-MONAI/MONAILabel/blob/main/sample-apps/segmentation_whole_heart/lib/train.py#L61) method if necessary. 


## Troubleshooting:

- Define the proper spacing
- Define the intensity normalization
- Should you crop the image? Define the cropping (i.e. foreground cropping, central cropping, etc)
- Define inverse transforms, if needed
- Label names should be the same in the YAML file as in the infer script