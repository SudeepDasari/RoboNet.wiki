We've provided some basic tutorials for how to browse and filter the dataset, load records into TensorFlow, and start training your first video prediction model!

# Installation and Downloading RoboNet
Installing the RoboNet repository is simple. If you're only interested in using the data and training models, your best option is to create a fresh python3 virtual environment and installing the RoboNet repository into it. 
```
git clone https://github.com/SudeepDasari/RoboNet.git
cd RoboNet
pip install -r requirements.txt
python setup.py develop
```

The handy gdown utility makes downloading RoboNet easy! Try:
```
pip install gdown
gdown https://drive.google.com/a/andrew.cmu.edu/uc?id=1BkqHzfRkfzgzCfc73NbNnPMK_rg3i1n9&export=download
tar -xzvf robonet_v3.tar.gz
```

RoboNet is a **large** dataset. If you'd like to get started ASAP with a small testing sample, you can download a small subset (~100M) as well. 
```
gdown <LINK>
tar -xvzf robonet_sample.tar.gz
```

# Viewing the Database
We've implemented various utility functions to make viewing and filtering the data in RoboNet easy! For example, to load all the RoboNet data and grab the subset of files collected on Sawyer robots try:
```
from robonet.datasets import load_metadata
all_robonet = load_metadata('~/path/to/hdf5')                       # path to folder you unzipped in step (1)
sawyer_data = all_robonet[all_robonet['robot'] == 'sawyer']         # pythonic filtering supported
sawyer_files = sawyer_data.get_shuffled_files()                     # gets shuffled list of sawyer files
```

# Loading Data into TensorFlow
At some point you'll likely want to use this data for training models. 

# Building a Robotics Environment
ADD LINK