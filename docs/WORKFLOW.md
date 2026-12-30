# SilverFile workflow routes

[Back to the walkthrough](../README.md)

```mermaid
flowchart TD
    UI[Browser: create and resume] --> I[Intake interview: one question at a time]
    I --> DB[(SQLite checkpoints and source answers)]
    I --> S{Workflow supervisor}
    S --> IP[Intake provider: validated handoff]
    IP --> S
    S -->|Send per document| E1[Extraction worker 1]
    S -->|Send per document| E2[Extraction worker N]
    E1 --> A[Aggregation and evidence reducer]
    E2 --> A
    A --> S
    S --> R[Eligibility and Rules with citations]
    R --> S
    S --> C[Computation via deterministic MCP tools]
    C --> S
    S --> D[Audit: independent deterministic replay]
    D --> S
    S --> V[Adversarial model review]
    V -->|Findings route back to owning worker| S
    S --> H[LangGraph human-review interrupt]
    H --> U[Staff correction or stop]
    U -->|Invalidate and recheck corrected source| S
    S --> G[Bounded loop and no-progress guard]
    G --> B[Blocked or stopped: no PDF]
    S -->|Current computation and both reviews clear| F[Draft ready for human review]
    F --> P[Four-page draft PDF and audit JSON]
    S -. saved state .-> DB
```

The diagram shows allowed routes, not simultaneous execution of every stage.
Only document extraction is the genuine parallel branch. The review/revise
cycle rechecks evidence. A human action cannot simply mark stale calculations
approved. Inspect [the graph implementation](../src/integration/graph.py) and tests
for routing, reducer behavior and explicit iteration/no-progress bounds.
