# TODO: upload a zip folder with models + hparam file for each experiment in the paper, and then describe how to reproduce it on the RoboNet wiki

# Visual Foresight

## Sawyer

## Franka

The experiment files and models for each of the Franka experiments can be found at:

_Franka (N=8000):_ https://drive.google.com/open?id=1mi5vBRGYoDy9oCODR78k0pnzFN6BPuff

_Franka (N=400):_ https://drive.google.com/open?id=1AFg2wSko1cvIu84WZlHLMjh8xJ9GD71O

_Robonet Pretrain + Franka Finetune (N=400):_ https://drive.google.com/open?id=1mt8CmFO6Jalfek5T4Scd7EL-tPSoV5RK


The code can be run by executing:

`rosrun foresight_rospkg run_robot.py franka <PATH to SRC>/visual_foresight/experiments/robonet/franka/franka.py --benchmark`

**NOTE**: The Franka code assumes that there is a separate robot control HTTP server running, which supports command requests over a REST API. This is because the Franka requires real time control, so the robot control server and Robonet video prediction/planning code must be run on separate machines. This Franka control server will depend on the robot configuration and type of underlying controller, so a prerequisite to use this code with the Franka is that you will need to have such a control server implemented.

## Kuka


# Inverse Model