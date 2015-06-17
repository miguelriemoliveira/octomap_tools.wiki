Welcome to the octomap_tools wiki!


Robot Jarvis:

How to copy files:

Run from a local computer:


``scp user@jarvis:PATH_TO_FILE_JARVIS PATH_TO_FILE_LOCAL``

# Running using multiple configurations and robots

## Jarvis with asus on the side

### Offline
Model given by logistic boxes

Camera point clouds coming from a bag file, as well as transforms from map to laser. Check [here](https://github.com/miguelriemoliveira/octomap_tools/blob/master/docs/frames_bag_file.pdf) for an example of how the tf tree should look like.

1. Run the bag file:

`roslaunch world_model_consistency_check playback.launch BAG_NAME:=bagfiles/stamina/stamina_jarvis_run2.bag`

2. Now launch the visualization of the compare_octrees demo:


`roslaunch ur5_with_asus_bringup model_check_with_regions_visualize.launch`


3. The next step is to launch the fake tf publisher, in order to connect the camera_link to the base_laser_navigation_link. This step closes the tf tree, connecting the decoupled nodes.


`roslaunch ur5_with_asus_bringup model_check_with_regions.launch model_pcd:=bagfiles/stamina/stamina_jarvis_run1_accumulated.pcd`
