# MONAI Label

The MONAI Label is a server-client system that facilitates interactive medical image annotation by using AI. It is an open-source and easy-to-install ecosystem that can run locally on a machine with one or two GPUs. Both server and client work on the same machine, so initially it doesn't support multiple users or communication with an external database. It shares the same principles with MONAI. This means it is modular, Pythonic, Extensible, Easy to debug, User friendly and Portable (use components/workflows via Python “import”)

MONAI Label is composed of the following key components: 

- Viewer (3D Slicer or OHIF)
- Viewer client 
- MONAI Label engine
- Algorithms (DeepGrow, DeepEdit, Active Learning techniques, deep learning models, etc)


# Viewer

## 3D Slicer (Slicer)

It is a free and open-source software package for medical image analysis and scientific visualization. Slicer is extensible, with powerful plug-in capabilities for adding algorithms and applications. Some of the features included in Slicer are multi-organ, support for multi-modality imaging (MRI, CT, US, nuclear medicine, and microscopy), and bidirectional interface for devices.

## Open Health Imaging Foundation (OHIF) viewer

It is an open-source and web-based medical image viewer. OHIF viewer supports DicomWeb and offers support for mapping to any proprietary and open-source API format. It supports viewing, annotating, and reporting on DICOM images in 2D (slices) and 3D (volumes). 


# Viewer client

This component handles calls/events created by the viewer and/or the available algorithms in the MONAI Label engine. 

# MONAI Label engine

The MONAI Label engine is a component that integrates all MONAI Label functionalities (active learning techniques, DeepEdit, DeepGrow, etc). It also has a REST API that allows communication between the MONAI OHIF client and the engine itself. 

# Algorithms

Available algorithms are DeepEdit, DeepGrow, U-Nets, and different active learning techniques

# MONAILabel Apps

Sample apps included with MONAI Label currently are the following.
* Left-ventricle semantic segmentation in the heart using both DeepEdit an DeepGrow.
* Spleen semantic segmentation using both DeepEdit and DeepGrow.
