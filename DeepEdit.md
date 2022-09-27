[DeepEdit](https://github.com/Project-MONAI/MONAILabel/tree/main/sample-apps/radiology#deepedit) is an algorithm that combines the power of two models in one single architecture. It allows the user to perform inference, as a standard segmentation method (i.e. UNet), and also to interactively segment part of an image using clicks ([Diaz-Pinto et al.](https://link.springer.com/chapter/10.1007/978-3-031-17027-0_2)). DeepEdit aims to facilitate the user experience and at the same time the development of new active learning techniques. 

### Training schema:

The training process of a DeepEdit App involves a combination of simulated clicks and standard training. As shown in the next figure, the input of the network is a concatenation of three tensors: image, positive (foreground) and negative (background) points or clicks. This model has two types of training: For some iterations, tensors representing the foreground and background points are zeros and for other iterations, positive and negative clicks are simulated so the model can receive inputs for interactive segmentation. For the click simulation, users can take advantage of the already developed [transforms](https://docs.monai.io/en/latest/_modules/monai/apps/deepgrow/transforms.html) and [engines](https://github.com/Project-MONAI/MONAI/tree/dev/monai/engines) in MONAI. 

![DeepEdit Schema for Training](https://github.com/Project-MONAI/MONAILabel/blob/main/docs/images/deepEdit_training.png)

### Inference schema:

As mentioned before, DeepEdit combined the power of a standard and an interactive segmentation algorithm in one single model. In the following schema, it is possible to see the two types of inputs this model can process: Standard segmentation (foreground and background points are zero) and interactive segmentation where the foreground and background points are represented in tensors.

![DeepEdit Schema for Testing](https://github.com/Project-MONAI/MONAILabel/blob/main/docs/images/DeepEdit_testing.png)