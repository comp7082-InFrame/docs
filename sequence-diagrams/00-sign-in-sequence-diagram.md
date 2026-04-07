## User Sign-In
```mermaid
sequenceDiagram
    autonumber
    actor Teacher
    participant SSR as Next.js Server
    participant FE as Frontend
    participant SB as Supabase Auth
    participant API as FastAPI Route
    participant DB as Database

    Teacher->>SSR: Request `/sign-in`
    SSR->>SB: `createSupabaseServerClient()`<br/>`auth.getUser()` with request cookies
    SB-->>SSR: `user | null`
    SSR-->>FE: Render `EmailPassword(user)`

    alt No authenticated user
        Teacher->>FE: Submit email and password
        FE->>SB: `getSupabaseBrowserClient()`<br/>`auth.signInWithPassword(email, password)`
        SB-->>FE: Session created
        SB-->>FE: `onAuthStateChange(session)`
        FE->>FE: `setCurrentUser(session.user)`<br/>`router.push("/")`
    else User already present
        FE->>FE: `currentUser` effect<br/>`router.push("/")`
    end

    FE->>SB: Subscribe to `auth.onAuthStateChange()`
    alt Event has no session user
        FE->>SB: `auth.getUser()`
        SB-->>FE: `actualUser.user | error`
    end
    FE->>API: `GET /api/users/{authUser.id}`
    API->>DB: Load app user by id
    DB-->>API: User row with role array
    API-->>FE: Stored user payload
    FE->>FE: `setStoredUser(...)`<br/>`setRole(...)`
```