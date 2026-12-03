```mermaid
flowchart TD
    A[Start] --> B[Enter ingredients]
    B --> C[Compare with recipes]
    C --> D{Recipe available?}
    D -->|Yes| E[Show recipe]
    D -->|No| F[Show missing ingredients]
```