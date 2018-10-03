
**This page builds on the [Human representation](Human-representation). Check that one first.**

Requirements
============

- track humans as soon as a face/a skeleton is detected
- when recognised, associated known humans to their face/skeleton
- make it possible to represent both visible persons and persons that are known but not (yet/anymore) visible

Relevant inputs/outputs
=======================

| Type                          | Typical ROS datatype                          | Example of application                                                            |
|-------------------------------|-----------------------------------------------|-----------------------------------------------------------------------------------|
| Face detection                | ROI                                           | OpenCV's Viola-Jones implementation, ``dlib``                                     |
| 6D head pose estimation       | ``tf`` frame                                  | ``OpenFace``, ``gazr``                                                            |
| Face recognition              | unique identifier + confidence                | OpenCV's EigenFaces/FischerFaces                                                  |
| Multi-modal human recognition | unique identifier                             |                                                                                   |
| Skeleton tracker              | set of ``tf`` frames                          | Kinect skeleton tracker, OpenNI NiTE tracker, ``OpenPose`` (primarily 2D, though) |
| Action units                  | Array of scalars                              | ``OpenFace``                                                                      |
| Emotions                      | Array of scalars (depending on emotion model) |                                                                                   |



Pipeline overview
-----------------

([version with colours](https://mermaidjs.github.io/mermaid-live-editor/#/edit/eyJjb2RlIjoiZ3JhcGggVERcblxuZmFjZV9yZWNvW2ZhY2UgcmVjb11cbnBvc2VfZXN0aW1bZmFjZSBkZXRlY3Rpb248YnIvPisgcG9zZSBlc3RpbWF0aW9uXVxuQ1tmYWNpYWwgbGFuZG1hcmtzXVxuRFtlbW90aW9ucyByZWNvXVxuc2tlbHRyYWNrW3NrZWxldG9uIHRyYWNrZXJdXG5VUkRGR0VOW2h1bWFuIFVSREYgZ2VuZXJhdG9yXVxuRlthZ2UvZ2VuZGVyIGRldGVjdG9yXVxuSFs8dHQ-aHVtYW5zX3NlcnZlcjwvdHQ-XVxuXG5zc2xbc291bmQgc291cmNlIGxvY2FsaXNhdGlvbl1cbnZhZFt2b2ljZSBhY3Rpdml0eSBkZXRlY3Rpb25dXG52b2ljZV9zZXBbdm9pY2Ugc2VwYXJhdGlvbl1cbnNwZWFrZXJfaWRbc3BlYWtlciBpZGVudGlmaWNhdGlvbl1cbnZvaWNlX21hdGNoZXJbdm9pY2UgbWF0Y2hlcl1cbnNwZWVjaF9yZWNvW3NwZWVjaCByZWNvXVxubmxwW05MUF1cblxubWF0Y2hpbmdbc2tlbC9mYWNlIG1hdGNoZXJdXG50b3BpY19sYW5kbWFya3NbXCIvZmFjaWFsX2xhbmRtYXJrczxici8-W0ZhY2VzTGFuZG1hcmtzLm1zZ11cIl1cbnRvcGljX2ltYWdlc1tcIi9jYW1lcmEvY29sb3I8YnIgLz4vY2FtZXJhL2RlcHRoPGJyLz5bSW1hZ2UubXNnXVwiXVxuXG50b3BpY19mYWNlc1tcIi9mYWNlczxici8-W0ZhY2VzLm1zZ11cIl1cbnRvcGljX3RmX2ZhY2VzW1wiL3RmPGJyLz48dHQ-ZmFjZV9bZmFjZUlEXTwvdHQ-XCJdXG50b3BpY190Zl9ib2R5W1wiL3RmPGJyLz48dHQ-Ym9keV9bYm9keUlEXTwvdHQ-XCJdXG50b3BpY19odW1hbnNbXCIvaHVtYW5zPGJyLz48dHQ-W1BlcnNvbi5tc2ddPC90dD5cIl1cblxudG9waWNfYXVkaW9bXCIvYXVkaW88YnIvPltBdWRpb0RhdGEubXNnXVwiXVxudG9waWNfYWN0aXZlX3ZvaWNlc1tcIi9hY3RpdmVfdm9pY2U8YnIvPjx0dD5bQXVkaW9EYXRhLm1zZ108L3R0PlwiXVxudG9waWNfdm9pY2VzW1wiL3ZvaWNlczxici8-PHR0PltWb2ljZXMubXNnXTwvdHQ-XCJdXG50b3BpY190Zl9hdWRpb1tcIi90ZlwiXVxudG9waWNfdGZfdm9pY2VbXCIvdGY8YnIvPjx0dD52b2ljZV9bdm9pY2VJRF08L3R0PlwiXVxudG9waWNfbGl2ZV90ZXh0W1wiL3Nwb2tlbl90ZXh0PGJyLz48dHQ-W0xpdmVUZXh0Lm1zZ108L3R0PlwiXVxuXG50b3BpY19pbWFnZXMgLS0-IHBvc2VfZXN0aW1cblxuXG50b3BpY19pbWFnZXMgLS0-IHNrZWx0cmFja1xuXG5wb3NlX2VzdGltIC0tPiB0b3BpY19mYWNlc1xuXG50b3BpY19mYWNlcyAtLT4gZmFjZV9yZWNvXG5cbnRvcGljX2ZhY2VzIC0tPiBDIFxudG9waWNfZmFjZXMgLS0-IEZcbnBvc2VfZXN0aW0gLS0-IHRvcGljX3RmX2ZhY2VzXG5cbkMgLS0-IHRvcGljX2xhbmRtYXJrc1xudG9waWNfbGFuZG1hcmtzIC0tPiBmYWNlX3JlY29cbnRvcGljX2xhbmRtYXJrcyAtLT4gRFxuXG5za2VsdHJhY2sgLS0-IHRvcGljX3RmX2JvZHlcbnRvcGljX3RmX2JvZHkgLS0-IG1hdGNoaW5nXG50b3BpY190Zl9mYWNlcyAtLT4gbWF0Y2hpbmdcbm1hdGNoaW5nIC0uIFwiICh1cGRhdGUpXCIgIC4tPiBIXG5cblxuZmFjZV9yZWNvIC0uIFwiKHVwZGF0ZSlcIiAuLT4gSFxuRiAtLiBcIih1cGRhdGUpXCIgLi0-IEhcblxudG9waWNfdGZfYm9keSAtLT4gVVJERkdFTiBcblVSREZHRU4gLS0gXCIgKHVyZGYpXCIgLS0-IHJ2aXpcblxudG9waWNfYXVkaW8gLS0-IHNzbFxuc3NsIC0tPiB0b3BpY190Zl9hdWRpb1xuXG50b3BpY19hdWRpbyAtLT4gdmFkXG52YWQgLS0-IHRvcGljX2FjdGl2ZV92b2ljZXNcbnRvcGljX2FjdGl2ZV92b2ljZXMgLS0-IHZvaWNlX3NlcFxudm9pY2Vfc2VwIC0tPiB0b3BpY192b2ljZXNcbnRvcGljX3ZvaWNlcyAtLT4gc3BlYWtlcl9pZFxuc3BlYWtlcl9pZCAtLT4gdm9pY2VfbWF0Y2hlclxudG9waWNfdm9pY2VzIC0tPiBzcGVlY2hfcmVjb1xuXG50b3BpY190Zl9hdWRpbyAtLT4gdm9pY2VfbWF0Y2hlclxudm9pY2VfbWF0Y2hlciAtLT4gdG9waWNfdGZfdm9pY2VcblxuXG5zcGVlY2hfcmVjbyAtLT4gdG9waWNfbGl2ZV90ZXh0XG50b3BpY19saXZlX3RleHQgLS0-IG5scFxuc3BlYWtlcl9pZCAtLiBcIih1cGRhdGUpXCIuLT4gSFxuXG5IIC0tPiB0b3BpY19odW1hbnMgXG5IIC0uIFwiKHF1ZXJpZXMpXCIuLT4gY2xpZW50NVsuLi5dIFxuXG5cbmNsYXNzRGVmIGludmlzaWJsZSBmaWxsOnRyYW5zcGFyZW50LHN0cm9rZS13aWR0aDowcHg7XG5jbGFzc0RlZiBvcmFuZ2UgZmlsbDojZjk2LHN0cm9rZTojMzMzLHN0cm9rZS13aWR0aDo0cHg7XG5jbGFzc0RlZiB0b3BpYyBmaWxsOiNmZmZmZGQsc3Ryb2tlLXdpZHRoOjBweCxmb250LXN0eWxlOml0YWxpYztcbmNsYXNzIGNsaWVudDEsY2xpZW50MixjbGllbnQzLGNsaWVudDQsY2xpZW50NSBpbnZpc2libGVcbmNsYXNzIHRvcGljX2xhbmRtYXJrcyx0b3BpY19mYWNlcyx0b3BpY190Zl9mYWNlcyx0b3BpY190Zl9ib2R5LHRvcGljX2ltYWdlcyx0b3BpY19hdWRpbyx0b3BpY19odW1hbnMsdG9waWNfYWN0aXZlX3ZvaWNlcyx0b3BpY192b2ljZXMsdG9waWNfdGZfYXVkaW8sdG9waWNfdGZfdm9pY2UsdG9waWNfbGl2ZV90ZXh0IHRvcGljIiwibWVybWFpZCI6eyJ0aGVtZSI6ImRlZmF1bHQifX0))

```mermaid
graph TD
graph TD

face_reco[face reco]
pose_estim[face detection<br/>+ pose estimation]
C[facial landmarks]
D[emotions reco]
skeltrack[skeleton tracker]
URDFGEN[human URDF generator]
F[age/gender detector]
H[<tt>humans_server</tt>]

ssl[sound source localisation]
vad[voice activity detection]
voice_sep[voice separation]
speaker_id[speaker identification]
voice_matcher[voice matcher]
speech_reco[speech reco]
nlp[NLP]

matching[skel/face matcher]
topic_landmarks["/facial_landmarks<br/>[FacesLandmarks.msg]"]
topic_images["/camera/color<br />/camera/depth<br/>[Image.msg]"]

topic_faces["/faces<br/>[Faces.msg]"]
topic_tf_faces["/tf<br/><tt>face_[faceID]</tt>"]
topic_tf_body["/tf<br/><tt>body_[bodyID]</tt>"]
topic_humans["/humans<br/><tt>[Person.msg]</tt>"]

topic_audio["/audio<br/>[AudioData.msg]"]
topic_active_voices["/active_voice<br/><tt>[AudioData.msg]</tt>"]
topic_voices["/voices<br/><tt>[Voices.msg]</tt>"]
topic_tf_audio["/tf"]
topic_tf_voice["/tf<br/><tt>voice_[voiceID]</tt>"]
topic_live_text["/spoken_text<br/><tt>[LiveText.msg]</tt>"]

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

topic_audio --> ssl
ssl --> topic_tf_audio

topic_audio --> vad
vad --> topic_active_voices
topic_active_voices --> voice_sep
voice_sep --> topic_voices
topic_voices --> speaker_id
speaker_id --> voice_matcher
topic_voices --> speech_reco

topic_tf_audio --> voice_matcher
voice_matcher --> topic_tf_voice


speech_reco --> topic_live_text
topic_live_text --> nlp
speaker_id -. "(update)".-> H

H --> topic_humans 
H -. "(queries)".-> client5[...] 


classDef invisible fill:transparent,stroke-width:0px;
classDef orange fill:#f96,stroke:#333,stroke-width:4px;
classDef topic fill:#ffffdd,stroke-width:0px,font-style:italic;
class client1,client2,client3,client4,client5 invisible
class topic_landmarks,topic_faces,topic_tf_faces,topic_tf_body,topic_images,topic_audio,topic_humans,topic_active_voices,topic_voices,topic_tf_audio,topic_tf_voice,topic_live_text topic
```

Related work
============

[Care-o-bot people detection pipeline](http://wiki.ros.org/cob_people_detection#Overview):

![people_detection_scheme](/uploads/237bde8506ce3bbf3484f38a95e7ca6f/people_detection_scheme.png)

This pipeline focuses on head detection (using RGB + depth), face tracking, and face recognition (using OpenCV's EigenFaces/FischerFaces)


Approaches to human recognition
-------------------------------

- face reco
- physical features
- tone of voice
- clothing (colors, etc)
- locations (office...)
- sound source localisation (tools like ``HARK``)
- ...
