# Pixhawk Setup 
This guide will walk users through the steps of setting up the Pixhawk Mini flight controller that is used onboard for our current AMAV quadcopter. This will also be where we begin to frequently document the most important Pixhawk parameter (essentially ANY parameter that is changed from the default setting). These Pixhawk parameters are altered using QGroundControl.
## QGroundControl Installation
1. Provided link for installation page: https://docs.qgroundcontrol.com/en/getting_started/download_and_install.html (working Sept 4, 2019).
Within the provided link are a set of instructions for Windows, Mac OS X, and Ubuntu Linux.
2. Once QGroundControl is downloaded, we are able to open it and proceed to the Pixhawk Setup.
## Using QGroundControl to connect to Pixhawk Mini
1. **What is the Pixhawk Mini?** Pixhawk Mini is an autpilot flight controller that we use to fly the quadcopter. Within the Pixhawk Mini's microSD, we install the "PX4 flight stack". Note: This installation is done using QGroundControl. 
### First Time Setup of the Pixhawk Mini

### Connection Methods for the Pixhawk to QGroundControl

# Documented Parameters Changed
## Parameters that Fixed Pre-Flight Error

## Parameters Necessary for use of Visual Inertial Odometry (VIO)
| Parameter Name | Default Value | Changed Value | Description|
| --- | --- | --- | --- |
| `EKF2_AID_MASK` | 0 | *23* |
##  Parameters 
| Parameter Name | Default Value | Changed Value | Description|
| --- | --- | --- | --- |
| `EKF2_RNG_AID` | disabled | *Range aid enabled* | |
| `EKF2_RNG_A_HMAX` | 5 | *10* |
| `EKF2_RNG_A_VMAX` | 1 | *0.1* |



