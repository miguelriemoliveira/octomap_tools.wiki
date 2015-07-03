Welcome to the octomap_tools wiki!

# Editing using cloud compare

Several steps are required 

`pcl_pcd2ply input.pcd output.ply`

Use cloud compare to edit output.ply, then save as output_edited.ply

Then load output_edited.ply using meshlab

and export mesh as ply (check option binary to save space), save to output_edited_meshlab.ply

Finally, convert back to pcd

`pcl_ply2pcd output_edited_meshlab.ply output_edited_meshlab.pcd`

and see the pcd file 

`pcl_viewer output_edited_meshlab.pcd -bc 1,1,1`

# Creating an octree from a bag file

`roslaunch world_model_consistency_check playback.launch BAG_NAME:=bagfiles/stamina/scene01/raw.bag `

`roslaunch point_cloud_spatial_filter bringup.launch`

`roslaunch world_model_consistency_check octomap_server.launch frame_id:=/world point_cloud_in:=/point_cloud_filter/points`

At the end of the bag file the octree can be recorded by running

`rosrun world_model_consistency_check octomap_msg2file _input:=/octomap_full`

# Robots

Currently, the octomap tools support two different robots, jarvis and UR5.

## Recording a bag file with the UR5 with asus

Must launch the ur5 robot drivers launch file

`roslaunch ur5_with_asus_bringup ur5_with_asus_bringup.launch`

You can also visualize the point cloud and the robot by launching rviz

Then, to record a bag file, run 

`roslaunch world_model_consistency_check record.launc`

I



## Recording a bag file with jarvis

The robot jarvis has ip 172.16.7.1 . If you want to use the _jarvis_ name instead of the ip add the following to you /ect/hosts file

172.16.7.1  jarvis

Now you can ssh to jarvis

ssh user@jarvis

Launch the camera driver

`roslaunch ur5_with_asus_calibration openni.launch publish_tf:=true`

The jarvis ros drivers should be launched automatically. We just need to start them using the following command:

`rosservice call /decision/play`

After that there should be a tf tree that looks like [this](https://github.com/miguelriemoliveira/octomap_tools/blob/master/docs/frames_bag_file.pdf) .

Start moving the robot around either using the automatic mode or in manual mode. Then, **record data by running**

`roslaunch world_model_consistency_check record.launch`

When you are done recording press ctrl-c in the terminal. The script creates a bag file named /tmp/auto.bag.

Check if the bag file is ok

rosbag info /tmp/auto.bag

Should have some hundred megabytes recorded. 
Also, check if there is not a gap without messages in the bag file (sometimes happens if you are filling the hard drive cache).

`ssh user@jarvis -X`

and then

`rosrun rqt_bag rqt_bag /tmp/auto.bag`

You should see something like this:

![Example the visualization of a bag file recorded from jarvis](https://github.com/miguelriemoliveira/octomap_tools/blob/master/docs/rqt_bag_example.png)

If everything looks ok, rename the bag file (as ~/bagfiles/stamina/stamina_jarvis_run1.bag)

`mv /tmp/auto.bag ~/bagfiles/stamina/stamina_jarvis_run1.bag`

And copy the bagfile from jarvis to local computer (run in a local terminal):

`scp user@jarvis:PATH_TO_FILE_JARVIS PATH_TO_FILE_LOCAL`

e.g. 

`scp user@jarvis:~/stamina_jarvis_run1.bag ~/bagfiles/stamina/stamina_jarvis_run1.bag`

# Creating Models of the Scenario

## Creating a Model of the scenario using the octomap

## Creating a Accumulated Point Cloud of the Model

We assume there is a bagfile which contains multiple views of a camera at _bagfiles/stamina/jarvis/lab/scene01/raw.bag_

In order to accumulate all point clouds in a pcd file, first 

* Playback the bag file

`roslaunch world_model_consistency_check playback.launch BAG_NAME:=bagfiles/stamina/jarvis/lab/scene01/raw.bag`

* And launch the publisher of the remaining tfs

`roslaunch ur5_with_asus_calibration publish_false_tf_jarvis.launch`

And then 

* Accumulate all point clouds in the bag file in a single pcd file

`rosrun world_model_consistency_check accumulatepointcloud2file input:=/camera/depth_registered/points _filename:=bagfiles/stamina/jarvis/lab/scene01/accumulated.pcd`

## Creating a Model of the scenario using the logistic regions

Now we can define regions in the space and mark them as free or occupied (logistic model editor), while viewing a representation of the complete scenario

* Run the logistic boxes editor

`roslaunch interactive_region_definition define_regions.launch model_pcd:=bagfiles/stamina/jarvis/lab/scene01/accumulated_edited.pcd`

You should see something like this

![Example of the logistic boxes editor](https://github.com/miguelriemoliveira/octomap_tools/blob/master/docs/region_definition.png)

# Comparing data with recorded model

## Jarvis with asus on the side - Offline using a bag file

Model given by logistic boxes

Camera point clouds coming from a bag file, as well as transforms from map to laser. Check [here](https://github.com/miguelriemoliveira/octomap_tools/blob/master/docs/frames_bag_file.pdf) for an example of how the tf tree should look like. Note that the tf tree is disconnected. After running step 3. bellow, a static transform publisher will closes the tf tree.

We assume that we have a model point cloud of the scenario given by as _bagfiles/stamina/stamina_jarvis_run1_accumulated.pcd_

and a bag file of the robot moving around the scenario given as _bagfiles/stamina/stamina_jarvis_run2.bag_

* Run the bag file:

`roslaunch world_model_consistency_check playback.launch BAG_NAME:=bagfiles/stamina/jarvis/lab/scene02/raw.bag`

* Now launch the visualization of the model check with regions demo:


`roslaunch ur5_with_asus_bringup model_check_with_regions_visualize.launch`


* Launch the model check with regions demo


`roslaunch ur5_with_asus_bringup model_check_with_regions.launch model_pcd:=bagfiles/stamina/jarvis/lab/scene01/accumulated_edited_downsampled.pcd`

## UR5 with asus tests for ROS curve

`roslaunch ur5_with_asus_bringup model_check_using_octrees.launch model:=scene01 target:=scene02`

and 

`roslaunch ur5_with_asus_bringup model_check_visualize.launch`