## Installation

One of the great things about using MONAI Label is that it is extremely easy to install and configure. With a simple **pip install monailabel** researchers can start using the platform.

If you'd like to go into more technical stuff or you want to contribute to the main project, please follow the next installation process:

### Ubuntu
```bash
  # One time setup (to pull monai with nvidia gpus)
  docker run -it --rm --gpus all --ipc=host --net=host -v /rapid/xyz:/workspace/ projectmonai/monai:0.5.2
  
  # Install monailabel 
  pip install git+https://github.com/Project-MONAI/MONAILabel#egg=monailabel
  
  # Download MSD Datasets
  monailabel datasets # list sample datasets
  monailabel datasets --download --name Task02_Heart --output /workspace/datasets/
  
  # Download Sample Apps
  monailabel apps # list sample apps
  monailabel apps --download --name deepedit --output /workspace/apps/
  
  # Start Server
  monailabel start_server --app /workspace/apps/deepedit --studies /workspace/datasets/Task02_Heart/imagesTr
```

### Windows

#### Pre Requirements
Make sure you have python 3.x version environment with PyTorch + CUDA installed.
- Install [python](https://www.python.org/downloads/)
- Install [cuda](https://developer.nvidia.com/cuda-downloads) (Faster mode: install CUDA runtime only)
- `python -m pip install --upgrade pip setuptools wheel`
- `pip install torch==1.8.1+cu111 torchvision==0.9.1+cu111 torchaudio===0.8.1 -f https://download.pytorch.org/whl/torch_stable.html`
- `python -c "import torch; print(torch.cuda.is_available())"`

#### MONAI Label

```bash
  pip install git+https://github.com/Project-MONAI/MONAILabel#egg=monailabel
  monailabel -h
  
  # Download MSD Datasets
  monailabel datasets # List sample datasets
  monailabel datasets --download --name Task02_Heart --output C:\Workspace\Datasets
  
  # Download Sample Apps
  monailabel apps # List sample apps
  monailabel apps --download --name deepedit --output C:\Workspace\Apps
  
  # Start Server
  monailabel start_server --app C:\Workspace\Apps\deepedit --studies C:\Workspace\Datasets\Task02_Heart\imagesTr
```

> Once you start the MONAI Label Server, by default it will be up and serving at http://127.0.0.1:8000/. Open the serving
  URL in the browser. It will provide you with the list of Rest APIs available.

### 3D Slicer

Refer to [3DSlicer](https://github.com/Project-MONAI/MONAILabel/tree/main/plugins/slicer) for installing and running the MONAI Label plugin in 3D Slicer.

### OHIF Viewer

Refer to [OHIF viewer](https://github.com/Project-MONAI/MONAILabel/tree/main/plugins/ohif) for running and using OHIF Viewer in MONAI Label. 
