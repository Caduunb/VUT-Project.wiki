# Tensorflow Object Detection API (TFODAPI)

## Prepare Dataset

There are other ways to make it. But, the way I learned:

### 1. Create a .yaml extension file. 

It is simply a plain text with .yaml at the end. On this file ([example](https://github.com/Caduunb/VUT-Project/blob/master/TFODAPI/tfodapi_dataset_test.yaml)), there should contain all information about the image bouding box:

* Label (e.g, 'ball')
* Coordinates (x_min, y_min, x_max, y_max)
* Absolute path for the image (/home/user/example/example.jpeg)

This file will be used as input for the script that creates the TFRecordfile.

**Easy way to create the .yaml**

There's a script named [create_yaml.py](https://github.com/Caduunb/VUT-Project/blob/master/TFODAPI/create_yaml.py) which takes the path of the images you want to label, prompts you a window for you to label them and then creates a .yaml file afterwards with all the bounding boxes information. All you have to change inside the file is the path to images, and the output .yaml file path.

*Please note that the up to day, the script only works with 1 label. So every bounding box will be related to 1 single class, e.g., macula. If you will use 2 or more different classes (e.g., macula and optic disc), the script will have to updated for that.*

### 2. Create .record extension file.

This file is needed as input for the Tensorflow Object Detection API. There's a [script](https://github.com/Caduunb/VUT-Project/blob/master/TFODAPI/create_tfRecordFile.py) that creates a .record file with the information provided by the .yaml file.

After creating the .record extension file, you're good to go to the training session. Remember to create both training.record and validation.record.

## Train your model

This is where I stopped. 

Add references to tutorials on training TFODAPI.
