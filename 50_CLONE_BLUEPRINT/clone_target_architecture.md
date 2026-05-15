# Clone Target Architecture

- Backend clone:
  - Auth adapter layer theo `channel_type`.
  - Token login endpoint.
  - Order create + charge confirm flow với state machine.
- Gameplay runtime:
  - Level loader đọc `Level_*.xml` -> collider graph.
- Frontend clone:
  - Screen flow `login -> main -> battle/result` + `main -> shop`.
