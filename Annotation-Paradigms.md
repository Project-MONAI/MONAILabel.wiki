MONAI Label currently employs the following annotation algorithms.

* [DeepGrow](DeepGrow) is a click-based interactive segmentation model, where the user can guide the segmentation with positive and negative clicks. The positive clicks are intended to guide the segmentation towards the region of interest while the negative clicks are used for neglecting the background.
* [DeepEdit](DeepEdit) is an algorithm that combines the power of two models in one single architecture. It allows the user to perform inference, as a standard segmentation method, and also to interactively segment part of an image using clicks.
* [Automated Segmentation](Automated-Segmentation) is the non-interactive paradigm available in MONAI Label. It allows the researcher to create a segmentation pipeline using a standard UNet or any [network available in MONAI](https://github.com/Project-MONAI/MONAI/tree/dev/monai/networks/nets) (i.e. UNet, Highresnet, ResNet, DynUnet, etc ) to automatically segment images.

