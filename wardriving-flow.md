# Flow Chart

# Continuous Target Reassessment Flow Chart

```mermaid
graph TD
    A[Start] --> B{Select Mode}
    B --> C[Fuzzing]
    B --> D[Jamming]
    C --> E{Select Target}
    D --> E{Select Target}
    E --> F[Specified Target] --> I[Wardrive!]
    E --> G[GUI Selected Target] --> J[Target Scan]
    E --> H[Indiscriminate Target] --> J[Target Scan]
    J --> K{Is GUI?}
    K --> L[GUI Selection] --> I[Wardrive!]
    K --> M[Choose Best Target] --> I[Wardrive!]
    I --> N{Reassess?}
    N --> O{Target Type}
    O --> F[Specified Target]
    O --> G[GUI Selected Target]
    O --> H[Indiscriminate Target]
    I --> N
```

* I don't think there would be target feedback in live wardriving, but perhaps an RX packet (ex: auth successful) could be used as feedback in this framework
