## Live Recognition and Attendance Update
```mermaid
sequenceDiagram
    autonumber
    actor Teacher
    participant FE as Frontend
    participant WS as Streaming Route
    participant Deps as Runtime Builder
    participant DB as Database
    participant Face as FaceService
    participant Pipe as Face Pipeline
    participant Presence as PresenceTracker
    participant Live as LivePresenceTracker
    participant Attend as SessionAttendanceService
    participant Camera as CameraService

    Teacher->>FE: Start live attendance for the created session
    FE->>WS: Open `ws://localhost:8000/ws/stream?session_id=...&class_id=...`

    WS->>Deps: `build_runtime_for_session(session_id, db)`
    Deps->>DB: Load `attendance_session`
    DB-->>Deps: Session with `class_id`
    Deps->>DB: Load class roster users with face encodings
    DB-->>Deps: Users + encodings
    Deps->>Face: `FaceService(known_encodings)`
    Face->>Pipe: `create_pipeline(settings)`
    Pipe-->>Face: Recognition pipeline ready
    Deps->>Presence: `PresenceTracker()`
    Deps->>Live: `LivePresenceTracker(ttl)`
    Deps-->>WS: `RecognitionRuntime(face_service, presence_tracker, live_presence_tracker, user_names)`

    WS->>Camera: `start()`
    Camera-->>WS: Camera ready

    loop Each processed frame
        Camera-->>WS: Raw frame
        WS->>Face: `process_frame(frame)`
        Face->>Pipe: `process_frame(frame)`
        Pipe-->>Face: Detected faces + embeddings
        Face-->>WS: Faces with `user_id`, `confidence`, `bbox`

        WS->>Live: `mark_seen(seen_user_ids)`
        WS->>Presence: `update(faces)`
        Presence-->>WS: Newly confirmed attendance events

        loop Each confirmed event
            WS->>Attend: `record_attendance_from_recognition(...)`
            Attend->>DB: Load explicit session
            Attend->>DB: Insert `recognition_history`
            Attend->>DB: Insert or update `attendance_record` as present
            Attend->>DB: Commit transaction
            Attend-->>WS: Session recorded
            WS-->>FE: `attendance_update(user_id, name, confidence, timestamp)`
        end

        WS->>WS: Add names and draw annotated face boxes
        WS->>Camera: `encode_frame(annotated_frame)`
        Camera-->>WS: JPEG bytes
        WS-->>FE: `frame(image, faces, timestamp)`
    end

    alt Client disconnects or stream ends
        WS->>Camera: `stop()`
    end
```