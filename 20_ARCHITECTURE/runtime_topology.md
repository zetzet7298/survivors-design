# Runtime Topology

```mermaid
flowchart LR
  C[Client] --> A[auth/auth_sdk/auth.php]
  C --> L[login/login.php]
  C --> O[bi/create_order.php]
  S[SDK Callback] --> P[bi/charge.php]
  A --> DB[(Auth DB)]
  L --> DB
  O --> CDB[(Charge Create Order DB)]
  P --> CDB
  P --> W[World Msg UDP Endpoint]
```
