
**This page is tightly related to the [Human representation](Human-representation) page. Check that one first.**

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


Pipeline overview
-----------------

([version with colours](https://mermaidjs.github.io/mermaid-live-editor/#/edit/eyJjb2RlIjoiZ3JhcGggTFJcblxuZmFjZV9yZWNvW2ZhY2UgcmVjb11cbnBvc2VfZXN0aW1bZmFjZSBkZXRlY3Rpb248YnIvPisgcG9zZSBlc3RpbWF0aW9uXVxuQ1tmYWNpYWwgbGFuZG1hcmtzXVxuRFtlbW90aW9ucyByZWNvXVxuc2tlbHRyYWNrW3NrZWxldG9uIHRyYWNrZXJdXG5VUkRGR0VOW2h1bWFuIFVSREYgZ2VuZXJhdG9yXVxuRlthZ2UvZ2VuZGVyIGRldGVjdG9yXVxuSFtodW1hbiBkYXRhYmFzZV1cbnNwZWVjaF9yZWNvW3NwZWVjaCByZWNvXVxubWF0Y2hpbmdbc2tlbC9mYWNlIG1hdGNoZXJdXG50b3BpY19sYW5kbWFya3NbXCIvZmFjaWFsX2xhbmRtYXJrczxici8-W0ZhY2VzTGFuZG1hcmtzLm1zZ11cIl1cbnRvcGljX2ltYWdlc1tcIi9jYW1lcmEvY29sb3I8YnIgLz4vY2FtZXJhL2RlcHRoPGJyLz5bSW1hZ2UubXNnXVwiXVxudG9waWNfYXVkaW9bXCIvYXVkaW88YnIvPltBdWRpb0RhdGEubXNnXVwiXVxudG9waWNfZmFjZXNbXCIvZmFjZXM8YnIvPltGYWNlcy5tc2ddXCJdXG50b3BpY190Zl9mYWNlc1tcIi90Zjxici8-PHR0PlVVSUQvaGVhZDwvdHQ-XCJdXG50b3BpY190Zl9ib2R5W1wiL3RmPGJyLz48dHQ-VVVJRC9ib2R5PC90dD5cIl1cblxudG9waWNfaW1hZ2VzIC0tPiBwb3NlX2VzdGltXG5cblxudG9waWNfaW1hZ2VzIC0tPiBza2VsdHJhY2tcblxucG9zZV9lc3RpbSAtLT4gdG9waWNfZmFjZXNcblxudG9waWNfZmFjZXMgLS0-IGZhY2VfcmVjb1xuXG50b3BpY19mYWNlcyAtLT4gQyBcbnRvcGljX2ZhY2VzIC0tPiBGXG5wb3NlX2VzdGltIC0tPiB0b3BpY190Zl9mYWNlc1xuXG5DIC0tPiB0b3BpY19sYW5kbWFya3NcbnRvcGljX2xhbmRtYXJrcyAtLT4gZmFjZV9yZWNvXG50b3BpY19sYW5kbWFya3MgLS0-IERcblxuc2tlbHRyYWNrIC0tPiB0b3BpY190Zl9ib2R5XG50b3BpY190Zl9ib2R5IC0tPiBtYXRjaGluZ1xudG9waWNfdGZfZmFjZXMgLS0-IG1hdGNoaW5nXG5tYXRjaGluZyAtLiBcIiAodXBkYXRlKVwiICAuLT4gSFxuXG5cbmZhY2VfcmVjbyAtLiBcIih1cGRhdGUpXCIgLi0-IEhcbkYgLS4gXCIodXBkYXRlKVwiIC4tPiBIXG5cbnRvcGljX3RmX2JvZHkgLS0-IFVSREZHRU4gXG5VUkRGR0VOIC0tIFwiICh1cmRmKVwiIC0tPiBydml6XG5cbnRvcGljX2F1ZGlvIC0tPiBzcGVlY2hfcmVjb1xuSCAtLiBcIihxdWVyaWVzKVwiLi0-IGNsaWVudDVbLi4uXSBcblxuY2xhc3NEZWYgaW52aXNpYmxlIGZpbGw6dHJhbnNwYXJlbnQsc3Ryb2tlLXdpZHRoOjBweDtcbmNsYXNzRGVmIG9yYW5nZSBmaWxsOiNmOTYsc3Ryb2tlOiMzMzMsc3Ryb2tlLXdpZHRoOjRweDtcbmNsYXNzRGVmIHRvcGljIGZpbGw6I2ZmZmZkZCxzdHJva2Utd2lkdGg6MHB4LGZvbnQtc3R5bGU6aXRhbGljO1xuY2xhc3MgY2xpZW50MSxjbGllbnQyLGNsaWVudDMsY2xpZW50NCxjbGllbnQ1IGludmlzaWJsZVxuY2xhc3MgdG9waWNfbGFuZG1hcmtzLHRvcGljX2ZhY2VzLHRvcGljX3RmX2ZhY2VzLHRvcGljX3RmX2JvZHksdG9waWNfaW1hZ2VzLHRvcGljX2F1ZGlvIHRvcGljIiwibWVybWFpZCI6eyJ0aGVtZSI6ImRlZmF1bHQifX0))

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

Related work
============

[Care-o-bot people detection pipeline](http://wiki.ros.org/cob_people_detection#Overview):

![people_detection_scheme](/uploads/237bde8506ce3bbf3484f38a95e7ca6f/people_detection_scheme.png)

This pipeline focuses on head detection (using RGB + depth)