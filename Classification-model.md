# Classification Model

## Prepare dataset

The [create_dataset.py](https://github.com/Caduunb/VUT-Project/blob/master/Classification/create_dataset.py) script takes the path of images, then, as it goes through the folders, it labels and compresses all of them into a .npz file. There's a label dictionary named labelDict, so the user will not get lost on which number corresponds to which label.

*Ideally, the classes would be saved in the correct order, {0: NoDR, 1: MildDR, 2: ModerateDR, 3: SevereDR, 4: ProliferativeDR}, but the script doesn't go through the folders in alphabetical order, which made it difficult to me to make it go in the order I wanted it to.*

## Train your model

You have to change the [model script's](https://github.com/Caduunb/VUT-Project/blob/master/Classification/classification_model.py) path to the .npz file.

## Use Tensorboard to visualize 

If you've installed tensorflow using "pip install --upgrade tensorflow" on your computer, you'll have TensorBoard installed already.