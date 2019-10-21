# TODO: upload a zip folder with models + hparam file for each experiment in the paper, and then describe how to reproduce it on the RoboNet wiki

# Visual Foresight

## Sawyer
Before running Sawyer experiments, make sure to start the required ROS nodes for the camera, gripper (if applicable), and Sawyer impedance control by running the following commands:
```
# in a new intera terminal
roslaunch foresight_rospkg start_cameras.launch   # run cameras

# in a new intera terminal
roslaunch foresight_rospkg start_gripper.launch   # start gripper node

# in a new intera terminal
roscd foresight_rospkg/launch
rosrun foresight_rospkg send_urdf_fragment.py     # (optional) stop after Sawyer recognizes the gripper
./start_impedance 
```

### View Generalization

For the view generalization experiments, we evaluate two models: one trained on Sawyer data with only the front viewpoint, and another trained on all Sawyer data (including multiple viewpoints). The experiment files and models for both setups can be found at:

_Only front view:_ https://drive.google.com/open?id=18D4xqMCd6ypRdXXMimQVmSazhL4modOg

_All views:_ https://drive.google.com/open?id=1Jl8bAxB7OQ5EPu6r4Tq9DQVkPp3n5XUr

To run benchmarks for these experiments, modify the `model_path` hyperparameter in the experiment file to point to the location of the downloaded model on your local machine. Then execute
`rosrun foresight_rospkg run_robot.py <robot_name> <path to experiment file> --benchmark`

## Franka

The experiment files and models for each of the Franka experiments can be found at:

_Franka (N=8000):_ https://drive.google.com/open?id=1mi5vBRGYoDy9oCODR78k0pnzFN6BPuff

_Franka (N=400):_ https://drive.google.com/open?id=1AFg2wSko1cvIu84WZlHLMjh8xJ9GD71O

_Robonet Pretrain + Franka Finetune (N=400):_ https://drive.google.com/open?id=1mt8CmFO6Jalfek5T4Scd7EL-tPSoV5RK


The code can be run by executing:

`rosrun foresight_rospkg run_robot.py franka <path to experiment file> --benchmark`

**NOTE**: The Franka code assumes that there is a separate robot control HTTP server running, which supports command requests over a REST API. This is because the Franka requires real time control, so the robot control server and Robonet video prediction/planning code must be run on separate machines. This Franka control server will depend on the robot configuration and type of underlying controller, so a prerequisite to use this code with the Franka is that you will need to have such a control server implemented.

## Kuka


# Inverse Model
For the inverse model experiments, we evaluate the same model, trained on both Sawyer and Franka data, on both robots. 
## Sawyer
The experiment file and model for the Sawyer experiments can be found at https://drive.google.com/drive/folders/1pmzgIX8604Z-v-Go7Nbe5K4hH1_884g4?usp=sharing

To run on the robot, modify the `model_path` hyperparameter in the Python experiment file provided above to point at the location of the model on your machine. Then run

`rosrun foresight_rospkg run_robot.py <robot_name> <path to experiment file> --benchmark`