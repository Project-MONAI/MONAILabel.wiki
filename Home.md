## What is MONAI Label?

MONAI Label is the Gym for medical image annotation. It is an Annotation-as-a-Service (AaaS) tool that allows researchers to develop and deploy AI-based annotation apps and make them available for use to clinicians and other researchers alike. MONAI Label application developers build labeling apps in a __serverless__ way, and their labeling apps are exposed as a service through the MONAI Label Server.

## Why use MONAI Label?

MONAI Label reduces the time and effort of annotating new datasets and enables the adaptation of AI to the task at hand by continuously learning from user interactions and data.
* MONAI Label allows researchers and developers to make continuous improvements to their apps by allowing them to interact with their apps at the user would.
* End-users (clinicians, technologists, and annotators in general) benefit from AI continuously learning and becoming better at understanding what the end-user is trying to annotate.

MONAI Label aims to fill the gap between developers creating new annotation applications, and the end users which want to benefit from these innovations.

## FAQs

- **What is a MONAILabel App?**

It is a software application that developers designed to run on the MONAILabel server. It is where researchers or developers define their own pipeline to facilitate the image annotation process. They can use the provided Slicer MONAI Label plugin or customize their own to process inputs and outputs sent to the App. An example of this is DeepEdit, which uses clicks provided by the user/clinician to facilitate the image annotation.

- **What is the difference between DeepGrow and DeepEdit?**

DeepGrow is a click-based interactive segmentation model, where the user can guide the segmentation with positive and negative clicks. The positive clicks are intended to guide the segmentation towards the region of interest while the negative clicks are used for neglecting the background (Sakinis, T., "Interactive segmentation of medical images through fully convolutional neural networks", <i>arXiv e-prints</i>, 2019). DeepEdit combines the power of this interactive model with a standard segmentation algorithm that only uses the only images to segment the organ of interest. This means DeepEdit allows the user to do both interactive and standard segmentation.


- **Does MONAILabel work for multiple labels?**

The provided MONAI Label Apps in version 0.1 were developed to work on single-label annotation. However, MONAI Label can easily support Apps that work for multiple label annotation.

- **Which image modalities MONAI Label supports?**

Users can develop MONAI Label Apps for any modality they want. Version 0.1 of MONAI Label made Apps available to work on CT and MR images. 

- **Does MONAILabel support multimodality images?**

Yes, but this depends more on the viewer than the MONAI Label Apps. Users can easily create Apps that process multimodality images. 

- **What is the difference between MONAILabel and NVIDIA Clara AI-Assisted Annotation (AIAA) tool?** 

For now, MONAI label is targeted for a single researchers/clinician user with a workstation. Whereas NVIDIA Clara AIAA can scale for multiple annotators being served from the same Annotation server using different clients. Another main difference is that MONAI Label allows the user to create App to train and test their own pipeline. NVIDIA Clara AIAA was mainly developed to perform inference.

- **Can I use other libraries different from MONAI to create a MONAILabel App?**

Yes, users can use any library they like. However, MONAI Label team recommends the use of MONAI as the primary library to create AI models. 


- **Does MONAILabel support other inputs such as ROI, Line, or closes curves from Slicer?**

Yes, users can send to the server any file their App uses as input. It can be points, segmentations, ROIs, etc

## Quickstart

For a quickstart on MONAI Label please visit the [README](https://github.com/Project-MONAI/MONAILabel/blob/main/README.md) file. For detailed information on the project, use cases, annotation paradigms please see below.

## Project Details
* [Project overview](Overview)
* [Use-cases](Use-cases)
* [DeepEdit](DeepEdit)
* [Key tools of MONAI Label](Key tools of MONAI Label)

## Related links
* [Website](https://monai.io/)
* [API documentation](https://monai.readthedocs.io/en/latest/)
* [Source code](https://github.com/Project-MONAI/MONAILabel)
* [Issue tracker](https://github.com/Project-MONAI/MONAILabel/issues)
* [Wiki](https://github.com/Project-MONAI/MONAILabel/wiki)