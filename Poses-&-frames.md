
*Sub-domain leaders*: Paul, Greg, Severin

References
----------
- [DH convention human body](https://www.researchgate.net/publication/230800715_Modelling_and_Simulation_of_Human-like_Movements_for_Humanoid_Robots)
- [Adapting human motion for robot control](http://my.me.queensu.ca/People/Deluzio/JAM/files/Pollard.pdf)
- [Human URDF and MoveIt](https://github.com/baxter-flowers/human_moveit_config)
- [ROS REP 120 - Coordinate frames for humanoid robots](http://www.ros.org/reps/rep-0120.html)


TF frames
---------

The frames described below are all children of the main ``body`` frame defined [here](https://git.brl.ac.uk/echos/ros4hri/wikis/agent#frame-conventions).

:speech_balloon: early proposal! to be discussed! See below for existing coordinates systems like Kinect.

For all TF frames: `Z` is pointing 'out of the body' or, by default up; `X` is pointing toward the natural limb direction or, by default, forward:

![body_frames](/uploads/b2a3ec38972dae66db0eba0dec5d6786/body_frames.png)

`/head`: placed on the sellion.

![body_frames_labels](/uploads/40edf37e269df228ddeb6055136c24df/body_frames_labels.png)

:speech_balloon: what about a `/torso` frame? the kinect/OpenNI provide it, but not openpose...

:speech_balloon: frame orientation: is it actually doable/useful?

Interfaces
----------

*Add here links to relevant message/service/action definitions. These must be created in the [hri_msgs](https://git.brl.ac.uk/echos/hri_msgs/tree/master) repo*


Curated list of packages
------------------------

Possible status: `NO_ROS_SUPPORT` :broken_heart:, `NEED_UPDATE_TO_NEW_MSGS` :yellow_heart:, `READY` :green_heart:

| Package                                           	| Short desc                                                	| Main dependencies 	| Main input msgs                	| Main output msgs                       	| Status              	|
|---------------------------------------------------	|-----------------------------------------------------------	|-------------------	|--------------------------------	|----------------------------------------	|---------------------	|
| [openni_tracker](http://wiki.ros.org/openni_tracker) | ROS wrapper for the original OpenNI NITE skeleton tracker |                   	| RGB+D images                   	| tf frames              	| `NEED_UPDATE_TO_NEW_MSGS` :yellow_heart: ?                    	|
| [kinect2_tracker](https://github.com/mcgi5sr2/kinect2_tracker) | ROS wrapper for OpenNI NITE using Kinect2 (via freenect2) 	| `freenect2` | none (talk to Kinect2 directly) | [see API](https://github.com/mcgi5sr2/kinect2_tracker#api) (tf + `peoples_*` topics |         `NEED_UPDATE_TO_NEW_MSGS` |
|                                                  	|                                                           	|                   	|                                	|                                        	|                     	|

Relevant projects/literature
----------------------------

- Kinect skeleton points:

![kinect-skeleton](/uploads/c68d9f036949675fcebeab64dfd93205/kinect-skeleton.png)

- Openpose skeletons:

![keypoints_pose_openpose](/uploads/c9d65dabf9e90400682ef9e224537a63/keypoints_pose_openpose.png)

- [Orrbec body tracker](https://orbbec3d.com/bodytracking-sdk/) (based on OpenNI):

![orbbec](/uploads/0161c0fef23b042b6a24b4c29f54a3e0/orbbec.png)

- `openni_tracker`  publishes the following TF frames:
 * `/head`
 * `/neck`
 * `/torso`
 * `/left_shoulder`
 * `/left_elbow`
 * `/left_hand`
 * `/right_shoulder`
 * `/right_elbow`
 * `/right_hand`
 * `/left_hip`
 * `/left_knee`
 * `/left_foot`
 * `/right_hip`
 * `/right_knee`
 * `/right_foot`
