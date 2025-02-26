
# 1. Xnat
## 1.1 What is Xnat 
According to [Xnat main site](https://www.xnat.org/), 
XNAT is an open source imaging informatics platform developed by the Neuroinformatics Research Group at Washington University. 
XNAT was originally developed at Washington University in the Buckner Lab, which is now located at Harvard University. 
It facilitates common management, productivity, and quality assurance tasks for imaging and associated data. 
Thanks to its extensibility, XNAT can be used to support a wide range of imaging-based projects. 

![xnat_intro](https://github.com/user-attachments/assets/f2a04860-708e-4c79-86d8-bd4adf112cc0)


Xnat provides the following features:
1- Full DICOM Integration and Anonymization: Get image data in, and keep PHI out
2- Secure Access & Permission Control: You decide who does what with your data.
3- Integrated Search & Reporting: Report on your image and clinical data together.
4- Pipeline Processing: Use the power of high-performance computing on your data.
5- Modular Extensibility: Expand the capabilities of your XNAT to meet your needs.
6- Developer Community: Benefit from an active and engaged set of XNAT power users.

## 1.2 Get to xnat site
Simplest way to get xnat up is using their docker compose to start xnat. 
You should follow instructions here https://github.com/NrgXnat/xnat-docker-compose 
![xnat_login](https://github.com/user-attachments/assets/0e3f0506-c063-48ac-ae26-b9fec6a9ece0)

## 1.3 setup xnat 
Frist time to log in to xnat you will setup some general information. 
You should create a project and push some dicom data to it. Xnat comes with a dicom receiver defaults to port 8104. 

# 2. Setup XNAT-OHIF
Next we need to set the address of monai label server in the xnat ohif plugin
```
USER_PASS="admin:admin"
AIAASERVERPORT="http://"+HOST_NAME+":8000"
ROOTURL=HOST_NAME+":81"
!curl -u $USER_PASS -X PUT "$ROOTURL/xapi/ohifaiaa/servers" \
        -H "accept: */*" -H "Content-Type: application/json" \
        -d "[ \"$AIAASERVERPORT\"]"
```

# 2.1 Start monai label with xnat datastore 

Monai label is able to use multiple data stores including cloud. Here we will point it to xnat datastore 
![monailabel_arch_xnat](https://github.com/user-attachments/assets/d213b4bf-f063-400a-b007-230f2e4a3de7)

```
export MONAI_LABEL_DATASTORE=xnat
export MONAI_LABEL_DATASTORE_USERNAME=admin
export MONAI_LABEL_DATASTORE_PASSWORD=admin

export MONAI_LABEL_DATASTORE_ASSET_PATH=$XNAT_DATA_ARCHIVE

# export MONAI_LABEL_DATASTORE_PROJECT=
# export MONAI_LABEL_DATASTORE_CACHE_PATH=
export MONAI_LABEL_DICOMWEB_CONVERT_TO_NIFTI=false

monailabel start_server --app apps/radiology --studies http://$HOST_NAME:80 --conf models segmentation_spleen
```

# 3. Auto Segmentation with Xnat OHIF

## 3.1 MONAI Label Plugin

Go to xnat then go to 
1. Click project1
2. Select any subject 
3. Click "view Images" on the right hand side 
![xnat_viewimage](https://github.com/user-attachments/assets/81d8d5ae-fcc8-4fc1-855a-4fcc626fa9e8)
4. From right hand side, Click on options --> preferences
![xnat_ohif_preference](https://github.com/user-attachments/assets/6be91d6c-fddf-4c0f-93e0-5b73b286f43f)
5. Select monai label from the experimental tab
![xnat_ohif_experimental](https://github.com/user-attachments/assets/ba0b8b20-9111-4011-b087-34576a01064c)
6. After step above, a new button `monai label` should appear in the `mask` toolbar
![xnat_ohif_select_ml](https://github.com/user-attachments/assets/974d27a4-4046-4642-833b-997558354bcf)

## 3.2 Run Auto Segmentation
Similar OHIF you will connect to monai label server and see all the models.
You should select a model and run inference to trigger a call to monai label to run inference.
After couple of minutes you would see the segmentation result in the OHIF viewer.

# Next steps
Check out wiki on how to setup an [AI deployment workflow](https://github.com/Project-MONAI/MONAILabel/wiki/Deployment-Setup-in-a-Hospital-setting-using-Xnat-and-Monai-label)