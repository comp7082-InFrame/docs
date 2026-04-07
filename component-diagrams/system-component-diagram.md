## System Component Diagram
```mermaid
  flowchart LR
    classDef user fill:#f8fafc,stroke:#475569,color:#0f172a,stroke-width:1px;
    classDef app fill:#eef2ff,stroke:#4f46e5,color:#1e1b4b,stroke-width:1px;
    classDef svc fill:#ecfeff,stroke:#0891b2,color:#083344,stroke-width:1px;
    classDef data fill:#ecfdf5,stroke:#059669,color:#052e16,stroke-width:1px;
    classDef ext fill:#fff7ed,stroke:#ea580c,color:#7c2d12,stroke-width:1px;

    user["User / Browser"]

    subgraph FE["frontend/ Next.js Web App"]
      direction TB
      ui["Pages & UI Components"]
      apiClient["REST Client<br/>src/services/api.ts"]
      wsClient["Streaming Client<br/>src/hooks/useWebSocket.ts"]
      authClients["Supabase Auth Clients<br/>browser-client.ts + server-client.ts"]
    end

    subgraph BE["backend/ FastAPI Service"]
      direction TB
      restApi["REST Route Layer<br/>/api/..."]
      wsRoute["WebSocket Streaming<br/>/ws/stream"]
      runtime["Recognition Runtime<br/>deps.py + services"]
    end

    supabase["Supabase Auth"]
    db["PostgreSQL Schema"]
    camera["Webcam / Camera Device"]

    user --> ui
    ui --> apiClient
    ui --> wsClient
    ui --> authClients

    authClients <--> supabase
    apiClient -->|HTTP JSON| restApi
    wsClient -->|WebSocket| wsRoute

    restApi -->|SQLAlchemy reads/writes| db
    wsRoute --> runtime
    runtime -->|attendance + roster data| db
    runtime -->|video capture| camera
    wsRoute -->|frames + attendance events| wsClient

    class user user
    class ui,apiClient,wsClient,authClients app
    class restApi,wsRoute,runtime svc
    class db data
    class supabase,camera ext
```