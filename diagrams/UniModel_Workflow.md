```mermaid
flowchart TD
    %% Legend
    subgraph Legend[Legend]
        L1["Surpass Admin/User Action (Rectangle)"]
        L2["Candidate Action (Circle)"]
    end
    
    subgraph Surpass - Item Authoring
        subgraph Test Wizard
            B["Create Tests"]
        end
        A["Create Items"] --> B
    end
    subgraph Surpass - Setup
        S1["Create Subjects"]
        S2["Create Users"]
        S3["Create Candidates"]
    end
    subgraph Surpass - Test Administration
        T1["Schedule Tests"]
        KG["Keycodes and PIN Generated"]
        PINM["PIN Available in Monitor Exam Screen"]
        T2a["Download Keycodes Report from Monitor Exam Screen"]
        T2b["Distribute keycodes"]
        R1["Results Uploaded"]
        D3{"Externally Marked?"}
        G["Exams Populate in Grade Screen"]
        S4["Exams Graded and Submitted"]
        A1["Exams Populate in Audit Screen"]
        R2["Exams Available for Candidate Review"]
        R3["Candidate Review Sessions Created & Keycodes Distributed"]
    end
    subgraph WebPortal
        R4(("Candidate Sits Review Session in Web Portal"))
    end
    subgraph Reporting
        REP1["Results Reports Available"]
    end
    subgraph Publisher
        PUB1["Export Exams (MCQ's, Essays, and File Attach items only)"]
    end
    subgraph LMS
        LMS1["Results Upload"]
    end
    S3 --> T1
    B --> T1
    S2 --> A
    T1 --> KG
    KG --> PINM
    PINM --> P2
    KG --> T2a
    T2a --> T2b
    T2b --> K
    S1
    subgraph SecureClient
        K(("Candidate enters keycode"))
        D{"In pre-session download window?"}
        P(("Download exam (locked)"))
        K2(("Candidate enters keycode"))
        T(("Download exam "))
        C(("Enter pre-test confirmations"))
        D2{"PIN Code Enabled?"}
        P2["Proctor Provides PIN to Candidates"]
        E(("Candidates Enter PIN"))
        F(("Candidates Take and Submit Test"))
    end
    K --> D
    D -- Yes --> P
    D -- No --> T
    T --> C
    P -- "Test Window Starts" --> K2
    K2 --> C
    C --> D2
    D2 -- Yes --> P2
    P2 --> E
    E --> F
    D2 -- No --> F
    F --> R1
    R1 --> D3
    D3 -- Yes --> A1
    D3 -- No --> G
    G --> S4
    S4 --> A1
    A1 -- "If External Marking" --> PUB1
    A1 --> R2
    R2 --> R3
    R3 --> R4
    A1 -- "Populate Nightly 12:00AM" --> REP1
    REP1 -- "CSV Export" --> LMS1
```

## Glossary of Terms

| Term | Description |
|------|-------------|
| **Create Items** | The process of authoring new exam questions or content within the assessment platform. |
| **Create Tests** | The assembly of items into a test or exam form. |
| **Create Subjects** | Setting up areas to store items and tests. Candidates and users are associated with Subjects to restrict access only to relevant content. Most often maps to University Courses. |
| **Create Users** | Adding or managing user accounts (e.g., staff, proctors, administrators) in the system. |
| **Create Candidates** | Registering or importing students or examinees who will take the tests. |
| **Schedule Tests** | Assigning dates, times, and settings for when tests will be administered. |
| **Keycodes and PIN Generated** | The system generates unique access codes and PINs for candidates to securely access their exams. |
| **PIN Available in Monitor Exam Screen** | The generated PIN is made available to proctors or administrators for secure distribution. |
| **Download Keycodes Report from Monitor Exam Screen** | Exporting a report containing all candidate keycodes for a scheduled exam. |
| **Distribute keycodes** | Providing candidates with their unique keycodes, typically via LMS or printed slips. |
| **Candidate enters keycode** | The candidate uses their keycode to access the exam on the SecureClient. |
| **In pre-session download window?** | A check to determine if the candidate is accessing the exam during a pre-defined window before the official test time. |
| **Download exam (locked)** | The exam is downloaded to the candidate's device but remains inaccessible until the test window opens. |
| **Test Window Starts** | The official start time for the exam, after which candidates can begin. |
| **Enter pre-test confirmations** | Candidates complete required confirmations (e.g., identity, NDA/Academic Integrity acknowledgment) before starting the test. |
| **PIN Code Enabled?** | A check to determine if an additional PIN is required for exam access. |
| **Proctor Provides PIN to Candidates** | The proctor gives the PIN to candidates. Acts as an extra security step and allows candidates to begin tests simultaneously. |
| **Candidates Enter PIN** | Candidates input the provided PIN to unlock the exam. |
| **Candidates Take and Submit Test** | The candidate completes and submits their exam. |
| **Results Uploaded** | Test results are uploaded to the system for processing. |
| **Externally Marked?** | A decision point to determine if the exam is marked in the Surpass Grade screen. If not, exam content (including responses) can be exported via the Surpass Publisher. |
| **Exams Populate in Grade Screen** | Exams become available for grading by authorized users. |
| **Exams Graded and Submitted** | Graders complete marking and submit the results. |
| **Exams Populate in Audit Screen** | Exams and results are available for review and audit. |
| **Export Exams (MCQ's, Essays, and File Attach items only)** | Exporting exam content for external marking or archiving. Currently supports multiple choice questions, essays, and file attach question types. |
| **Exams Available for Candidate Review** | Candidates can review their completed exams, typically after grading and audit. |
| **Candidate Review Sessions Created & Keycodes Distributed** | Review sessions are scheduled and access codes are distributed to candidates (similar to exam day process). |
| **Candidate Sits Review Session in Web Portal** | Candidates log in to the web portal (https://my.surpass.com/launchtest) to review their exams. |
| **Results Reports Available** | Reports summarizing exam results are generated and made available to users. |
| **CSV Export** | Exporting results data in CSV format for use in other systems. |
| **Results Upload** | Importing results into an external Learning Management System (LMS). |
