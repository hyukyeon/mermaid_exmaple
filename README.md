# Mermaid Examples

여러 종류의 Mermaid 차트 예제를 모아둔 저장소입니다. GitHub에서 README를 열어 다이어그램 렌더링을 확인하세요.

---

## Flowchart
```mermaid
flowchart TD
  A[Start] --> B{Is it working?}
  B -- Yes --> C[Celebrate]
  B -- No --> D[Fix it]
  D --> B
```

## Sequence Diagram
```mermaid
sequenceDiagram
  participant Alice
  participant Bob
  Alice->>Bob: Hello Bob, how are you?
  Bob-->>Alice: I am good thanks!
```

## Gantt Chart
```mermaid
gantt
  title Project Timeline
  dateFormat  YYYY-MM-DD
  section Development
  Planning      :a1, 2026-05-01, 7d
  Implementation:after a1, 14d
  Testing       : 2026-05-22, 5d
```

## Class Diagram
```mermaid
classDiagram
  class Animal {
    +String name
    +int age
    +void makeSound()
  }
  class Dog {
    +String breed
    +void bark()
  }
  Animal <|-- Dog
```

## State Diagram
```mermaid
stateDiagram-v2
  [*] --> Idle
  Idle --> Running : start
  Running --> Paused : pause
  Paused --> Running : resume
  Running --> Idle : stop
```

## Entity Relationship (ER) Diagram
```mermaid
erDiagram
  CUSTOMER ||--o{ ORDER : places
  ORDER ||--|{ LINE_ITEM : contains
  CUSTOMER }|..|{ DELIVERY_ADDRESS : uses
```

## Pie Chart
```mermaid
pie
  title Market Share 2026
  "Product A" : 45
  "Product B" : 25
  "Product C" : 30
```

## Git Graph
```mermaid
gitGraph
  commit id: "Initial commit"
  branch develop
  commit id: "Add feature"
  checkout main
  merge develop
```

## Journey
```mermaid
journey
  title User Signup
  section Sign up
    Visit site: 5: User
    Fill form: 3: User
    Confirm email: 2: User
```

---

뷰어: GitHub, VSCode의 Mermaid 플러그인, 또는 https://mermaid.live/ 에 붙여넣어 확인하세요.


```mermaid
flowchart TD  
    %% 시작  .
    Start([Start]) --> I_Init[i = 0]

    %% i 루프  
    I_Init --> I_Cond{i < N?}  
    I_Cond -- Yes --> J_Init[j = 0]  
    I_Cond -- No --> End([End])

    %% j 루프  
    J_Init --> J_Cond{j < M?}  
    J_Cond -- Yes --> K_Init[k = 0]  
    J_Cond -- No --> I_Inc[i = i + 1]

    %% k 루프  
    K_Init --> K_Cond{k < P?}  
    K_Cond -- Yes --> Body[// kernel body<br/>process(i,j,k)]  
    K_Cond -- No --> J_Inc[j = j + 1]

    %% 루프 증감 및 되돌아가기  
    Body --> K_Inc[k = k + 1]  
    K_Inc --> K_Cond  
    J_Inc --> J_Cond  
    I_Inc --> I_Cond  
```
