# Mermaid Examples

여러 종류의 Mermaid 차트 예제를 모아둔 저장소입니다. GitHub에서 README를 열어 다이어그램 렌더링을 확인하세요.

> **Mermaid**는 텍스트 기반으로 다이어그램을 그릴 수 있는 도구입니다. 마크다운 코드 블록에 ` ```mermaid ` 를 사용하면 GitHub, VSCode 등에서 자동으로 렌더링됩니다.

---

## Flowchart

> **Flowchart(흐름도)**는 프로세스나 알고리즘의 흐름을 시각화합니다.  
> `TD`는 위→아래(Top-Down) 방향을 의미하며, `LR`(Left-Right) 등도 사용할 수 있습니다.  
> 노드 모양: `[]` 직사각형, `{}` 마름모(조건 분기), `()` 둥근 모서리.

```mermaid
flowchart TD
  A[Start] --> B{Is it working?}
  B -- Yes --> C[Celebrate]
  B -- No --> D[Fix it]
  D --> B
```

## Sequence Diagram

> **Sequence Diagram(시퀀스 다이어그램)**은 시스템 또는 객체 간의 메시지 교환 순서를 표현합니다.  
> `->>` 는 실선 화살표(동기 호출), `-->>` 는 점선 화살표(응답/비동기)를 나타냅니다.  
> API 호출 흐름, 인증 과정, 마이크로서비스 간 통신 등을 문서화할 때 유용합니다.

```mermaid
sequenceDiagram
  participant Alice
  participant Bob
  Alice->>Bob: Hello Bob, how are you?
  Bob-->>Alice: I am good thanks!
```

## Gantt Chart

> **Gantt Chart(간트 차트)**는 프로젝트 일정과 작업 간의 의존 관계를 시각화합니다.  
> `dateFormat`으로 날짜 형식을 지정하고, `section`으로 단계를 구분합니다.  
> `after a1` 처럼 이전 태스크 ID를 참조해 의존 관계를 표현할 수 있습니다.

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

> **Class Diagram(클래스 다이어그램)**은 객체지향 설계에서 클래스 구조와 관계를 표현합니다.  
> `+`는 public, `-`는 private, `#`는 protected 접근 제어자를 나타냅니다.  
> `<|--` 는 상속(inheritance) 관계를 표현하며, 화살표가 부모 클래스를 향합니다.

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

> **State Diagram(상태 다이어그램)**은 시스템이 가질 수 있는 상태와 전이 조건을 표현합니다.  
> `[*]`는 시작/종료 상태를 나타내며, `-->` 뒤의 레이블이 전이 조건(트리거)입니다.  
> UI 컴포넌트 상태 관리, 게임 로직, 워크플로우 설계에 활용됩니다.

```mermaid
stateDiagram-v2
  [*] --> Idle
  Idle --> Running : start
  Running --> Paused : pause
  Paused --> Running : resume
  Running --> Idle : stop
```

## Entity Relationship (ER) Diagram

> **ER Diagram(개체-관계 다이어그램)**은 데이터베이스의 테이블 구조와 관계를 표현합니다.  
> `||--o{` 기호는 관계의 카디널리티(1:N, N:M 등)를 나타냅니다.  
> 예: `||` = 정확히 하나, `o{` = 0개 이상(zero or more).

```mermaid
erDiagram
  CUSTOMER ||--o{ ORDER : places
  ORDER ||--|{ LINE_ITEM : contains
  CUSTOMER }|..|{ DELIVERY_ADDRESS : uses
```

## Pie Chart

> **Pie Chart(원형 차트)**는 전체에서 각 항목이 차지하는 비율을 시각화합니다.  
> `title`로 제목을 설정하고, 각 항목에 숫자 값을 지정하면 비율이 자동으로 계산됩니다.  
> 시장 점유율, 예산 배분, 설문 결과 등을 표현할 때 유용합니다.

```mermaid
pie
  title Market Share 2026
  "Product A" : 45
  "Product B" : 25
  "Product C" : 30
```

## Git Graph

> **Git Graph(깃 그래프)**는 Git 브랜치 전략과 커밋 히스토리를 시각화합니다.  
> `branch`로 새 브랜치를 생성하고, `checkout`으로 브랜치를 전환하며, `merge`로 병합합니다.  
> 팀의 브랜칭 전략(Git Flow, GitHub Flow 등)을 문서화하는 데 유용합니다.

```mermaid
gitGraph
  commit id: "Initial commit"
  branch develop
  commit id: "Add feature"
  checkout main
  merge develop
```

## Journey

> **Journey(사용자 여정 다이어그램)**은 사용자가 특정 목표를 달성하기까지의 단계별 경험을 표현합니다.  
> 각 단계에 점수(1~5)를 부여해 UX 만족도를 시각화할 수 있습니다.  
> 제품 설계, UX 리서치, 고객 경험 분석에 활용됩니다.

```mermaid
journey
  title User Signup
  section Sign up
    Visit site: 5: User
    Fill form: 3: User
    Confirm email: 2: User
```

---

## Triple Nested Loop Flowchart

> 아래는 3중 중첩 루프(`i`, `j`, `k`)를 순서도로 표현한 예제입니다.  
> 각 루프의 조건 분기(`{조건}`)와 증감 단계, 루프 본체를 명확하게 구분하여 알고리즘 흐름을 한눈에 파악할 수 있습니다.  
> 행렬 연산, 이미지 처리, 커널 연산 등 중첩 반복 알고리즘 시각화에 활용할 수 있습니다.

```mermaid
flowchart TD  
    %% 시작  .
    Start([Start]) --> I_Init[i = 0]

    %% i 루프: 외부 루프 (행 순회)
    I_Init --> I_Cond{i < N?}  
    I_Cond -- Yes --> J_Init[j = 0]  
    I_Cond -- No --> End([End])

    %% j 루프: 중간 루프 (열 순회)
    J_Init --> J_Cond{j < M?}  
    J_Cond -- Yes --> K_Init[k = 0]  
    J_Cond -- No --> I_Inc[i = i + 1]

    %% k 루프: 내부 루프 (깊이 순회)
    K_Init --> K_Cond{k < P?}  
    K_Cond -- Yes --> Body[// kernel body<br/>process(i,j,k)]  
    K_Cond -- No --> J_Inc[j = j + 1]

    %% 루프 증감 및 되돌아가기  
    Body --> K_Inc[k = k + 1]  
    K_Inc --> K_Cond  
    J_Inc --> J_Cond  
    I_Inc --> I_Cond  
```

---

뷰어: GitHub, VSCode의 Mermaid 플러그인, 또는 https://mermaid.live/ 에 붙여넣어 확인하세요.
