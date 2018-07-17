Human detection/reconition/identification pipeline
==================================================

**This page is tightly related to the [Human representation](agent) page. Check that one first.**

Requirements:

- track humans as soon as detected
- match tracked humans to known ones as soon as possible

Sources:

- head pose estimation: `/tf` 6D face location
- face recognition: `UUID` + confidence + own database of recognised faces?
- multi-model human recognition: `UUID` + confidence
- skeleton tracker: set of `/tf` frames
- database of known humans: `human database`

How to recognise humans?

- face reco, of course, but...
- physical features
- tone of voice
- clothing (colors, etc)
- locations (office...)
- sound source localisation
- ...



Matching state:

- `NEW` (detected human, not yet identified)
- `CANDIDATE` (potential match, not 100%)
- `KNOWN` (matched for sure)

Question:

- face/body matching?
- when/where/how do we create new 'known humans'?

Related work
------------

The Care-o-bot project developed a completed pipeline for face detection and face recognition, documented here: http://wiki.ros.org/cob_people_detection#Detailed_Documentation

Illustration of their pipeline, taken from the ROS wiki:

![people_detection_scheme](https://git.brl.ac.uk/uploads/echos/ros4hri/ece533d766/people_detection_scheme.png)

Proposed pipeline
-----------------

```mermaid
graph LR

face_reco[face reco]
pose_estim[face detection<br/>+ pose estimation]
C[facial landmarks]
D[emotions reco]
skeltrack[skeleton tracker]
URDFGEN[human URDF generator]
F[age/gender detector]
H[human database]
speech_reco[speech reco]
matching[skel/face matcher]
topic_landmarks["/facial_landmarks<br/>[FacesLandmarks.msg]"]
topic_images["/camera/color<br />/camera/depth<br/>[Image.msg]"]
topic_audio["/audio<br/>[AudioData.msg]"]
topic_faces["/faces<br/>[Faces.msg]"]
topic_tf_faces["/tf<br/><tt>UUID/head</tt>"]
topic_tf_body["/tf<br/><tt>UUID/body</tt>"]

topic_images --> pose_estim


topic_images --> skeltrack

pose_estim --> topic_faces

topic_faces --> face_reco

topic_faces --> C 
topic_faces --> F
pose_estim --> topic_tf_faces

C --> topic_landmarks
topic_landmarks --> face_reco
topic_landmarks --> D

skeltrack --> topic_tf_body
topic_tf_body --> matching
topic_tf_faces --> matching
matching -. " (update)"  .-> H


face_reco -. "(update)" .-> H
F -. "(update)" .-> H

topic_tf_body --> URDFGEN 
URDFGEN -- " (urdf)" --> rviz

topic_audio --> speech_reco
H -. "(queries)".-> client5[...] 

classDef invisible fill:transparent,stroke-width:0px;
classDef orange fill:#f96,stroke:#333,stroke-width:4px;
classDef topic fill:#ffffdd,stroke-width:0px,font-style:italic;
class client1,client2,client3,client4,client5 invisible
class topic_landmarks,topic_faces,topic_tf_faces,topic_tf_body,topic_images,topic_audio topic
```
