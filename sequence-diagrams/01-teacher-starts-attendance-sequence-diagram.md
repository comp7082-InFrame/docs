## Teacher Starts Attendance Session
```mermaid
sequenceDiagram
    autonumber
    actor Teacher
    participant FE as Frontend
    participant API as FastAPI Route
    participant DB as Database

    Teacher->>FE: Open `StartSessionDialog`
    Teacher->>FE: Confirm class, room, duration, and start
    FE->>API: `POST /api/sessions/`<br/>`{ class_id, teacher_id, room_id, start_time, end_time }`

    API->>DB: Validate class exists
    DB-->>API: Class row
    API->>DB: Validate teacher exists and has `"teacher"` role
    DB-->>API: Teacher row
    API->>DB: Validate room exists
    DB-->>API: Room row
    API->>DB: Validate teacher is assigned to class
    DB-->>API: Scheduled class assignment
    API->>DB: Insert `attendance_session`
    DB-->>API: Created `AttendanceSession`
    API-->>FE: `AttendanceSessionResponse`

    FE->>FE: `setSession(response)`<br/>`setSessionID(response.id)`<br/>`setActiveSession(...)`
```