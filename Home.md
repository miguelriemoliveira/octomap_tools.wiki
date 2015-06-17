Welcome to the octomap_tools wiki!


Robot Jarvis:

How to copy files:

Run from a local computer:


``scp user@jarvis:PATH_TO_FILE_JARVIS PATH_TO_FILE_LOCAL``

# Running using multiple configurations and robots

## Jarvis with asus on the side

### Offline
Model given by logistic boxes

Camera point clouds coming from a bag file, as well as transforms from map to laser


 ``roslaunch world_model_consistency_check playback.launch BAG_NAME:=bagfiles/stamina/stamina_jarvis_run2.bag``

[here](https://github.com/miguelriemoliveira/octomap_tools/wiki/Run-Stamina-Change-Detection-using-logistic-boxes-model)