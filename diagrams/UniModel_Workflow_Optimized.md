# Optimized University Model Workflow

```mermaid
flowchart TD
    subgraph Legend["Legend - User Types & Systems"]
        L1["🔵 Admin/Staff Actions"]
        L2["🟢 Candidate Actions"] 
        L3["🟡 System Processes"]
        L4["🟠 External Systems"]
    end

    subgraph Phase1["Phase 1: Setup & Content Creation"]
        S1["🔵 Create Subjects"]
        S2["🔵 Create Users"] 
        S3["🔵 Create Candidates"]
        A["🔵 Create Items"]
        B["🔵 Create Tests"]
        S2 --> A
        A --> B
    end

    subgraph Phase2["Phase 2: Test Scheduling & Distribution"]
        T1["🔵 Schedule Tests"]
        KG["🟡 Generate Keycodes & PINs"]
        PINM["🔵 Monitor Exam Screen"]
        T2a["🔵 Download Keycode Report"]
        T2b["🔵 Distribute Keycodes"]
        T1 --> KG
        KG --> PINM
        KG --> T2a
        T2a --> T2b
    end

    subgraph Phase3["Phase 3: Exam Delivery"]
        K["🟢 Enter Keycode"]
        D{"🟢 Pre-session Download?"}
        P["🟢 Download Exam (Locked)"]
        K2["🟢 Re-enter Keycode"]
        T["🟢 Download Exam (Direct)"]
        C["🟢 Pre-test Confirmations"]
        D2{"🟢 PIN Required?"}
        P2["🔵 Proctor Provides PIN"]
        E["🟢 Enter PIN"]
        F["🟢 Take & Submit Test"]
        
        K --> D
        D -->|Yes| P
        D -->|No| T
        P --> K2
        K2 --> C
        T --> C
        C --> D2
        D2 -->|Yes| P2
        D2 -->|No| F
        P2 --> E
        E --> F
    end

    subgraph Phase4["Phase 4: Assessment & Grading"]
        R1["🟡 Results Upload"]
        D3{"🔵 External Marking?"}
        G["🔵 Grade Screen"]
        S4["🔵 Submit Grades"]
        PUB1["🔵 Export via Publisher"]
        EXT["🟠 External Marking System"]
        A1["🔵 Audit Screen"]
        
        R1 --> D3
        D3 -->|No| G
        D3 -->|Yes| PUB1
        G --> S4
        S4 --> A1
        PUB1 --> EXT
        EXT --> A1
    end

    subgraph Phase5["Phase 5: Results & Reporting"]
        R2["🔵 Enable Candidate Review"]
        R3["🔵 Create Review Sessions"]
        R4["🟢 Candidate Review Portal"]
        REP1["🟡 Generate Reports"]
        CSV["🟡 CSV Export"]
        LMS["🟠 LMS Integration"]
        
        R2 --> R3
        R3 --> R4
        REP1 --> CSV
        CSV --> LMS
    end

    Phase1 --> Phase2
    Phase2 --> Phase3
    Phase3 --> Phase4
    Phase4 --> Phase5
    
    S3 --> T1
    B --> T1
    PINM --> P2
    T2b --> K
    F --> R1
    A1 --> R2
    A1 --> REP1
```