Basic Key tools of MONAI Label:

## Classes and Interfaces of a MONAI Label App:

MONAI Label App

- **[Active Learning](https://github.com/Project-MONAI/MONAILabel/blob/main/monailabel/interfaces/tasks/strategy.py):** Currently, MONAI Label offers all the necessary callbacks needed to implement active learning techniques. However, for version 0.1, MONAI Label Apps used the simplest random sampling technique to fetch the next image. More info can be found in the [Active Learning](https://github.com/Project-MONAI/MONAILabel/wiki/Active-Learning) Section


- **[Inference](https://github.com/Project-MONAI/MONAILabel/blob/main/monailabel/interfaces/tasks/infer.py):** This interface (class) allows the developer to use or define the inference task in the MONAI Label App. This means, all the inference transforms, [types of inferrers](https://docs.monai.io/en/latest/inferers.html) (i.e. simple inferrer, sliding window inferrer, etc) and post transforms.

- **[Training](https://github.com/Project-MONAI/MONAILabel/blob/main/monailabel/interfaces/tasks/train.py):** This interface (class) allows the developer to use or redefine the training task for their own MONAI Label App. In this class, researchers can use their own transforms for pre-processing, post-processing, declare the validation dataset and the type of inferrer for validation time.

- **Custom transforms:** In this file developers can create their custom transforms to apply on the dataset before, after, or during training the AI algorithm.


- **Main file:** In this file developers can instantiate the [App class/interface](https://github.com/Project-MONAI/MONAILabel/blob/main/monailabel/interfaces/app.py) to create their own MONAI Label App

- **Info file:** In this YAML file users can specify the different hyperparameters needed in the MONAI Label App such as learning rate, batch size, label names, whether to use pretrained model or not, etc 


- **Custom requirements file:** Custom requirements for the MONAI Label App. In this file, researchers have the option of specifying the external libraries use in their App ([TensorFlow](https://github.com/tensorflow), [Catalyst](https://github.com/catalyst-team/catalyst), [Kornia](https://kornia.github.io/) etc)
