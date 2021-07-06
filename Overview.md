# MONAI Label

The MONAI Label is a server-client system that facilitates interactive medical image annotation by using AI. It is an open-source and easy-to-install ecosystem that can run locally on a machine with one or two GPUs. Both server and client work on the same machine, so initially it doesn't support multiple users or communication with an external database. It shares the same principles with MONAI. This means it is modular, Pythonic, Extensible, Easy to debug, User friendly and Portable (use components/workflows via Python “import”)

MONAI Label is composed of the following key components: 

- [MONAI Label Server](https://github.com/Project-MONAI/MONAILabel/tree/main/monailabel/endpoints)
- [MONAI Label Sample Apps](https://github.com/Project-MONAI/MONAILabel/tree/main/sample-apps)
  - [DeepGrow](https://github.com/Project-MONAI/MONAILabel/tree/main/sample-apps/generic_deepgrow)
  - [DeepEdit](https://github.com/Project-MONAI/MONAILabel/tree/main/sample-apps/generic_deepedit)
  - [Automatic Segmentation (UNet)](https://github.com/Project-MONAI/MONAILabel/tree/main/sample-apps/generic_segmentation)
- MONAI Label Sample Datasets
- 3DSlicer Viewer

## MONAI Label Server

The MONAI Label server allows/serves the integration of functionalities: active learning techniques, [DeepEdit](https://github.com/Project-MONAI/MONAILabel/wiki/DeepEdit), [DeepGrow](https://github.com/Project-MONAI/MONAILabel/wiki/DeepGrow), etc. It has a [REST API](https://github.com/Project-MONAI/MONAILabel/blob/main/docs/images/MONAILabel_API.png) that allows communication between the MONAI Label server and the client (i.e. Slicer plugin, OHIF plugin, etc). 

## MONAI Label Sample Apps

The currently available [sample apps in MONAI Label](https://github.com/Project-MONAI/MONAILabel/tree/main/sample-apps) are the following.
* Left-atrium semantic segmentation in the heart using both DeepEdit and DeepGrow.
* Spleen semantic segmentation using both DeepEdit and DeepGrow.
* Lung and vertebra segmentation on CT images using DeepEdit
* Multiple label segmentation (i.e. [heart ventricles segmentation](https://github.com/Project-MONAI/MONAILabel/tree/main/sample-apps/segmentation_heart_ventricles) and [liver and tumor](https://github.com/Project-MONAI/MONAILabel/tree/main/sample-apps/segmentation_liver_and_tumor))

## MONAI Label Sample Datasets

Among other datasets, MONAI Label uses the [Medical Segmentation Decathlon](http://medicaldecathlon.com/) datasets to showcase how easy is to create MONAI Label Apps using the three different paradigms: DeepGrow, DeepEdit and automatic segmentation

## 3DSlicer Viewer

This Slicer module handles calls/events created by the user interaction and MONAI Label server. Current version supports click interaction and allows the user to upload images and labels. Additional interactions such as closed curves, ROI or any other are supported by the MONAI Label server. A researcher can modify this plugin to make it more dynamic or customised to their MONAI Label Apps.
