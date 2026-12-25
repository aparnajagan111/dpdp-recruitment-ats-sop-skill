# Recruitment Data Protection — Native Flowcharts

## 1. Data Collection
```mermaid
flowchart TD
    A[Requirement Identified] --> B[Define Purpose]
    B --> C[Identify Required Data]
    C --> D[Review Processing Ground]
    D --> E[Prepare Privacy Notice]
    E --> F[Configure ATS & Access]
    F --> G[Collect Data]
    G --> H[Store Securely]
    H --> I[Use for Approved Purpose]
```

## 2. ATS Vendor Due Diligence
```mermaid
flowchart TD
    A[Identify ATS Provider] --> B[Due Diligence]
    B --> C[Assess Security]
    C --> D[Storage & Transfers]
    D --> E[Subprocessors]
    E --> F[Rights & Erasure]
    F --> G{Satisfactory?}
    G -->|No| H[Remediation Required]
    H --> B
    G -->|Yes| I[Legal Approval]
    I --> J[Execute DPA]
    J --> K[Authorise Vendor]
```

## 3. Candidate Rights Request
```mermaid
flowchart TD
    A[Request Submitted] --> B[Register]
    B --> C[Verify Identity]
    C --> D{Classify}
    D -->|Access| E[Retrieve Info]
    D -->|Correction| F[Fix Record]
    D -->|Erasure| G[Check Legal Retention]
    D -->|Grievance| H[Investigate]
    D -->|Nomination| I[Verify Nominee]
    E --> J[Legal Review]
    F --> J
    G --> J
    H --> J
    I --> J
    J --> K[Implement Action]
    K --> L[Notify Candidate]
    L --> M[File Evidence & Close]
```

## 4. Breach Response (Recruitment)
```mermaid
flowchart TD
    A[Suspected Breach] --> B[Report to Security]
    B --> C[Contain]
    C --> D[Preserve Logs]
    D --> E[Notify Legal]
    E --> F[Assess Affected Candidates]
    F --> G[Determine Notification Duties]
    G --> H[Send Notices]
    H --> I[Remediate]
    I --> J[RCA & Lessons]
    J --> K[Close]
```
