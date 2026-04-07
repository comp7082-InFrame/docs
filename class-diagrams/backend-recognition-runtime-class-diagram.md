## Backend Recognition Runtime Class Diagram
```mermaid
  classDiagram
  direction TB

  class RecognitionRuntime {
    +face_service
    +presence_tracker
    +live_presence_tracker
    +user_names
  }

  class FaceService {
    +known_encodings
    +threshold
    +extract_face_encoding(image)
    +process_frame(frame)
    +add_encoding(user_id, encoding)
    +remove_encoding(user_id)
  }

  class FaceRecognitionPipeline {
    +process_frame(frame)
    +extract_embedding(image)
  }

  class FaceDetector {
    <<abstract>>
    +detect(image)
  }

  class DetectedFace {
    +bbox
    +landmarks_5pt
    +score
  }

  class RetinaFaceDetector
  class YuNetDetector

  class FaceEmbedder {
    <<abstract>>
    +embed(aligned_face)
    +embed_batch(aligned_faces)
  }

  class ArcFaceEmbedder

  class PresenceTracker {
    +update(detections)
    +reset()
    +get_confirmed_ids()
    +get_status_for_display(user_id)
  }

  class PresenceState {
    <<enumeration>>
    ABSENT
    ENTERING
    PRESENT
  }

  class AttendanceEvent {
    +user_id
    +confidence
    +timestamp
  }

  class LivePresenceTracker {
    +mark_seen(user_ids, seen_at)
    +prune(now)
    +is_currently_seen(user_id, now)
    +get_current_ids(now)
  }

  class CameraService {
    +start()
    +stop()
    +read_frame()
    +get_frames()
    +encode_frame(frame, quality)
  }

  RecognitionRuntime --> FaceService : face_service
  RecognitionRuntime --> PresenceTracker : presence_tracker
  RecognitionRuntime --> LivePresenceTracker : live_presence_tracker
  FaceService --> FaceRecognitionPipeline : _pipeline
  FaceRecognitionPipeline --> FaceDetector : detector
  FaceRecognitionPipeline --> FaceEmbedder : embedder
  FaceDetector <|-- RetinaFaceDetector
  FaceDetector <|-- YuNetDetector
  FaceEmbedder <|-- ArcFaceEmbedder
  FaceDetector ..> DetectedFace : returns
  PresenceTracker --> PresenceState : tracks
  PresenceTracker ..> AttendanceEvent : emits
```