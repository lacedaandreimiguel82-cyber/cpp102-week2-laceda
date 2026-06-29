Problem 1
```mermaid
flowchart TD
A([Start]) --> B[/Input grade/]
B --> C{Is grade >= 60?}
C -- Yes --> D[/Display Passed/]
C -- No --> E[/Display Failed/]
D --> F([End])
E --> F
```

Problem 2

```mermaid
flowchart TD
A([Start]) --> B[/Input number/]
B --> C{Is number >= 0?}
C -- Yes --> D[/Display Positive/]
C -- No --> E[/Display Negative/]
D --> F([End])
E --> F
```

Problem 3
```mermaid
flowchart TD
A([Start]) --> B[/Input number/]
B --> C{Is number >= 0?}
C -- Yes --> D[/Display Positive/]
C -- No --> E[/Display Negative/]
D --> F([End])
E --> F
```