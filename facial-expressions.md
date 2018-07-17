Facial expressions
==================

*Sub-domain leaders*: Kem. Severin

Relevant projects/literature
----------------------------

*Add here links to relevant references*

Interfaces
----------

- [hri_msgs/FacialLandmarks](https://git.brl.ac.uk/echos/hri_msgs/blob/master/msg/FacialLandmarks.msg): define (with naming) 70 facial landmarks


Curated list of packages
------------------------

Possible status: `NO_ROS_SUPPORT` :broken_heart:, `NEED_UPDATE_TO_NEW_MSGS` :yellow_heart:, `READY` :green_heart:

| Package                                           	| Short desc                                                	| Main dependencies 	| Main input msgs                	| Main output msgs                       	| Status              	|
|---------------------------------------------------	|-----------------------------------------------------------	|-------------------	|--------------------------------	|----------------------------------------	|---------------------	|
| [gazr](https://github.com/severin-lemaignan/gazr) 	| Detect faces + head pose estimation + 3D facial landmarks 	|  OpenCV; dlib     	| Image (RGB); Depth (optional) 	|  `tf`; `PointCloud` (facial landmarks) 	| :yellow_heart: `NEED_UPDATE_TO_NEW_MSGS` 	|
|                                                   	|                                                           	|                   	|                                	|                                        	|                     	|
|                                                   	|                                                           	|                   	|                                	|                                        	|                     	|
