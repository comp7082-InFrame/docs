## Backend Component Diagram
```mermaid
  flowchart TB
    classDef entry fill:#eef2ff,stroke:#4f46e5,color:#1e1b4b,stroke-width:1px;
    classDef route fill:#ede9fe,stroke:#7c3aed,color:#3b0764,stroke-width:1px;
    classDef svc fill:#ecfeff,stroke:#0891b2,color:#083344,stroke-width:1px;
    classDef recog fill:#f0fdf4,stroke:#16a34a,color:#14532d,stroke-width:1px;
    classDef data fill:#eff6ff,stroke:#2563eb,color:#1e3a8a,stroke-width:1px;
    classDef ext fill:#fff7ed,stroke:#ea580c,color:#7c2d12,stroke-width:1px;

    client["Frontend REST / WS Clients"]

    subgraph APP["FastAPI Application"]
      direction TB
      main["Entrypoint & Lifespan<br/>app/main.py"]
      apiRouter["REST Router Assembly<br/>app/api/routes/__init__.py"]

      subgraph ROUTES["REST Route Layer"]
        direction LR
        lookupRoutes["Lookup & Scheduling Routes<br/>campus, building, room, term,<br/>courses, classes"]
        attendanceRoutes["Attendance & Session Routes<br/>sessions.py, attendance.py, roster.py"]
        enrollmentRoutes["User / Enrollment Routes<br/>students.py, teachers.py,<br/>users.py, face_registration.py"]
      end

      streamingRoute["Streaming WebSocket Route<br/>app/api/routes/streaming.py"]
      deps["Runtime / Dependency Wiring<br/>app/api/deps.py"]
    end

    subgraph SERVICES["Service Layer"]
      direction LR
      sessionSvc["Session Attendance Service<br/>record recognition, create session,<br/>mark absences"]
      presenceSvc["Presence Tracking Services<br/>PresenceTracker + LivePresenceTracker"]
      photoSvc["User Photo Service<br/>decode image, extract embedding,<br/>persist photo data"]
      faceSvc["Face Service<br/>known encodings + face matching"]
      cameraSvc["Camera Service<br/>capture frames + JPEG encode"]
    end

    subgraph RECOG["Face Recognition Stack"]
      direction TB
      pipeline["FaceRecognitionPipeline<br/>app/face/pipeline.py"]
      backends["Detector + Embedder Backends<br/>retinaface / yunet + ArcFace"]
    end
    pg["PostgreSQL Schema<br/>tables + required views"]
    assets["Face Model Assets<br/>InsightFace pack + YuNet ONNX"]
    uploads["Upload Storage<br/>uploads/"]
    camera["Camera Device"]

    client --> lookupRoutes
    client --> attendanceRoutes
    client --> enrollmentRoutes
    client -->|WebSocket| streamingRoute
    streamingRoute -->|frames + attendance events| client

    main --> apiRouter
    main --> streamingRoute
    main --> deps
    main --> dbLayer

    apiRouter --> lookupRoutes
    apiRouter --> attendanceRoutes
    apiRouter --> enrollmentRoutes

    lookupRoutes --> dbLayer

    attendanceRoutes --> dbLayer
    attendanceRoutes --> sessionSvc

    enrollmentRoutes --> dbLayer

    streamingRoute --> deps
    streamingRoute --> faceSvc
    streamingRoute --> presenceSvc
    streamingRoute --> sessionSvc
    streamingRoute --> cameraSvc
    streamingRoute --> dbLayer

    deps -->|load known users / build runtime| dbLayer
    deps --> faceSvc
    deps --> presenceSvc

    photoSvc --> faceSvc
    photoSvc --> uploads

    faceSvc --> pipeline

    sessionSvc --> dbLayer
    cameraSvc --> camera
    dbLayer --> pg

    class main,apiRouter,deps entry
    class lookupRoutes,attendanceRoutes,enrollmentRoutes,streamingRoute route
    class sessionSvc,presenceSvc,photoSvc,faceSvc,cameraSvc svc
    class pipeline,backends recog
    class dbLayer,pg data
    class client,assets,uploads,camera ext
```