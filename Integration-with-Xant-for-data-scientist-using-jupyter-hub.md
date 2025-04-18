
Here we describe how data scientist can run training and inference on xnat data without any help from IT. This is achieved using xnat jupyter hub plugin. We will walk you through setting up:
* Xnat jupyter plugin and installing monai label gpu enabled image
* Running monai label with reverse proxy so xnat can call into it
* Container service to run inference on all data in a project 

## 1. Setup 

### 1.1 XNAT Jupyter Integration
Xnat jupyter integration is very well documented [here](https://wiki.xnat.org/jupyter-integration/). You need to check the [compatibility matrix](https://wiki.xnat.org/jupyter-integration/xnat-jupyterhub-version-compatibility-matrix) then download the plugin into the xnat plugin folder.  Your IT should follow the installation instructions as [here](https://wiki.xnat.org/jupyter-integration/deployment). Once installed correctly xnat admin should be able to follow instructions [here](https://wiki.xnat.org/jupyter-integration/jupyter-server-setup) to set up the jupyter environments. Xnat instructions makes you test with the basic data scientist container. You should pull this image xnat/datascience-notebook and configure jupyter environment. Next you should test that you can launch jupyter instance form xnat and see the data folders 

### 1.2 Adding monai label container 
The above setup enables you to see your xnat data. However, you don’t have access to gpus or monai label. For this you need to pull image from [aharouni334/xnat_monailabel_codeserver](https://hub.docker.com/r/aharouni334/xnat_monailabel_codeserver) from docker hub 
 and setup the jupyter environment for it following steps [here](https://wiki.xnat.org/jupyter-integration/jupyter-server-setup). This container has monai core 1.4, monai label 0.8.4 as well as vscode enabled. Once everything is setup correctly you can launch a jupyter lab instance using image above to get access to xnat data, monai label, and your gpu as shown below
![image](https://github.com/user-attachments/assets/98d35ed0-ae80-4bc2-bb7a-457b36b82fd5)
You also have access to vscode in the browser so you can edit your files easily to write your monai label apps. Your admin would have need to configure the workspaces in the xnat jupyter plugin so you have persistent storage. 
![image](https://github.com/user-attachments/assets/23fa9ccd-0cbb-49bf-acae-80b69db6c65f)

## 2. Starting monai label with reverse proxy 
You should start monai label server by following steps in this [integration with xnat wiki](https://github.com/Project-MONAI/MONAILabel/wiki/Integration-with-Xant-Research-PACS)
This would start monai label server on port 8000, However, this port is internal to the jupyter instance you are in. In order to expose this port we have installed a reverse proxy in the jupyter container. To check that monai label server is running try the url 
http://basurl/proxy/8000/info/ the base url should be something as http://your_xnat_ip/jupyterhub/user/<yourusername>/<random_number_as_20250418T190212372Z>

## 3. Setup curl command with token
In this step we need to add a new command for xnat using the container service which will run a curl command to monai label. 
This is similar to the setup we did in 
However, here we need to modify the curl command to use a token and use the reverse proxy. 

### 3.1 Get jupyter hub token
Go to url http://<xnatip>/jupyterhub/hub/token. 
You would need to login with the same xnat username/ password 
![image](https://github.com/user-attachments/assets/3e9a2117-c4be-4913-a006-c6fe80714fae)
click new token and copy it 

### 3.2 Create new command 
Go to plugin settings --> image & commands then create new command. 
use json below to add the command 
```
{
  "name": "jupyter_monailabel_project",
  "label": "jupyter_monailabel_project",
  "description": "Curl to monai label to run infer for all series of a project",
  "version": "1.0",
  "schema-version": "1.0",
  "image": "curlimages/curl:latest",
  "type": "docker",
  "command-line": "curl -H 'Authorization: Bearer [jh_token]' -X 'POST' [monailabel_host]/[jh_user]/[jh_lab_id]/proxy/[monailabel_port]'/xnat/infer/'[monailabel_model]'?scope=project&run_sync=true' -H 'accept: application/json' -H 'Content-Type: application/json' -d '{\"image_ids\":[\"[PRJ_ID]/nosubject/noaccs/noscan/nosess\"] }' ",
  "override-entrypoint": true,
  "mounts": [],
  "environment-variables": {
    "monailabel_port": "8000",
    "monailabel_host": "http://10.110.20.70/jupyterhub/user"
  },
  "ports": {},
  "inputs": [
    {
      "name": "project_id",
      "description": "The project id where the output DICOM should be stored to; if not provided the project id of the input series will be used.",
      "type": "string",
      "required": false,
      "replacement-key": "[PRJ_ID]",
      "command-line-flag": "",
      "command-line-separator": "",
      "select-values": []
    },
    {
      "name": "monailabel_model",
      "description": "model name to run",
      "type": "string",
      "required": true,
      "replacement-key": "[monailabel_model]",
      "command-line-flag": "",
      "command-line-separator": "",
      "select-values": []
    },
    {
      "name": "jh_token",
      "description": "Jupyter hub token",
      "type": "string",
      "required": true,
      "replacement-key": "[jh_token]",
      "command-line-flag": "",
      "command-line-separator": "",
      "select-values": []
    },
    {
      "name": "jh_user",
      "description": "Jupyter hub user name",
      "type": "string",
      "required": true,
      "replacement-key": "[jh_user]",
      "command-line-flag": "",
      "command-line-separator": "",
      "select-values": []
    },
    {
      "name": "jh_lab_id",
      "description": "Jupyter hub lab id ",
      "type": "string",
      "required": true,
      "replacement-key": "[jh_lab_id]",
      "command-line-flag": "",
      "command-line-separator": "",
      "select-values": []
    }
  ],
  "outputs": [],
  "xnat": [
    {
      "name": "user_monailabel_project",
      "description": "Jupyter Monai Label project",
      "contexts": [
        "xnat:projectData"
      ],
      "external-inputs": [
        {
          "name": "project",
          "description": "Input project",
          "type": "Project",
          "required": true,
          "load-children": false
        }
      ],
      "derived-inputs": [
        {
          "name": "project-id",
          "type": "string",
          "required": true,
          "provides-value-for-command-input": "project_id",
          "user-settable": false,
          "load-children": true,
          "derived-from-wrapper-input": "project",
          "derived-from-xnat-object-property": "label",
          "multiple": false
        }
      ],
      "output-handlers": []
    }
  ],
  "reserve-memory": 1000,
  "network": "dli-network",
  "container-labels": {},
  "generic-resources": {},
  "ulimits": {},
  "secrets": []
}
```
After creating the command you will need to enable it from the command configurations. 
You would also need to enable it for your project by going to project settings as shown below.
![image](https://github.com/user-attachments/assets/f691a027-7381-4663-9bbe-babc0c2efef5)


## 4. Run inference on all scans in the project
Once you create the command and enabled it, you should see a new command appear for your project as shown below  

![image](https://github.com/user-attachments/assets/c51f8052-64f9-4d77-abd4-ad8851db5c10)

Then you can should add information to run the command. you need your username, token you generated and the labID. labID is the numbers you can find in the jupyter lab url. if the url is http://xnat_ip/jupyterhub/user/admin/20250418T233921162Z/lab then you should use 20250418T233921162Z as your labID

![image](https://github.com/user-attachments/assets/9fe8786c-2c6b-41cb-ad2a-5e57ed9fb209)


## See Also
- Refer to [xnat integration wiki](https://github.com/Project-MONAI/MONAILabel/wiki/Integration-with-Xant-Research-PACS) for monai label set up with xnat
- Refer to this wiki on how to setup an [AI deployment workflow](https://github.com/Project-MONAI/MONAILabel/wiki/Deployment-Setup-in-a-Hospital-setting-using-Xnat-and-Monai-label)
