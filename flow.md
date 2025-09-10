```mermaid
flowchart TD
    A[Start Migration Script] --> B{Check PagerDuty API Integration}
    B -->|Working| C[Move to Step 2]
    B -->|Not Working| D[Raise Warning] --> C
    C --> E[Remove Patch from Crossplane CRD Object]
    E -->|Success| F[Re-enables ArgoCD Sync & Turns ON GKE Nodepools]
    E -->|Failure| G[Raise HIGH Priority Alert] --> H[Start Fallback Mechanism]
    F --> I[Disable Cast AI Autoscaling Policies]
    I --> J[Read Environment Variables: batch-size & parallel-runs]
    J --> K[Select Sets of Cast AI Nodes Based on Batch Size]
    K --> L[Start Parallel Drain Operations]
    L --> M[Drain Nodes Respecting PDBs]
    M --> N{Drain Timeout Reached?}
    N -->|No| O[Continue Draining]
    O --> N
    N -->|Yes| P[Force Drain Remaining Nodes]
    P --> Q[Delete Cast Managed Nodes]
    Q --> R{More Node Sets to Process?}
    R -->|Yes| K
    R -->|No| S[GKE Autoscaler Takes Over]
    S --> T[Scale Cluster to 50% Overprovisioning]
    T --> U[Continue Managing Operations Till End of Day]
    U --> V[Migration Complete]
    %% Fallback Mechanism
    H --> W[Alert Customer to Manually Remove Patch]
    W --> X[Customer Removes Crossplane CRD Patch]
    X --> Y[Customer Sets skipPatch=true]
    Y --> Z[Retrigger Job with skipPatch=true]
    Z --> I
    %% Parallel Monitoring Job
    AA[Parallel Monitoring Job<br/>Runs Every 15 Minutes] --> BB{Cast AI Managed Nodes Found?}
    BB -->|Yes| CC[Create Alert]
    BB -->|No| DD[Continue Monitoring]
    CC --> DD
    DD --> EE[Wait 15 Minutes] --> BB
    %% Styling
    classDef startEnd fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    classDef process fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    classDef decision fill:#fff3e0,stroke:#e65100,stroke-width:2px
    classDef alert fill:#ffebee,stroke:#b71c1c,stroke-width:2px
    classDef fallback fill:#fce4ec,stroke:#880e4f,stroke-width:2px
    classDef monitoring fill:#e8f5e8,stroke:#1b5e20,stroke-width:2px
    class A,V startEnd
    class C,E,F,I,J,K,L,M,O,P,Q,S,T,U process
    class B,N,R,BB decision
    class D,G,CC alert
    class H,W,X,Y,Z fallback
    class AA,DD,EE monitoring
