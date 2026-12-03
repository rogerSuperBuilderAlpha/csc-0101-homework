# System design: brute force

Class:
Problem:

Draw a flowchart of the brute-force solution in mermaid style. Tag each failure point with F1, F2, or F3.

```mermaid
flowchart TD
    Start([Start])
    Start --> Step[Step]
    Step --> Decision{Decision?}
    Decision -->|yes| Done([End])
    Decision -->|no| Step
```

## Failure points

For each tag, say what fails and when.

- F1:
- F2:
- F3:
