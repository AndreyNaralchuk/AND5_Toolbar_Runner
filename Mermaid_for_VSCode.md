# Mermaid for VS Code: Colored Diagram Examples

This file collects the Mermaid diagram types that VS Code 1.121 and later render in the built-in Markdown preview, as listed in `README.md` in this folder. Every diagram is colored. Types that are only "Not verified" in `README.md` are not included. Examples of the same type are grouped in one chapter.

## 1. Flowchart — `flowchart`

Example of an order processing flow. Colors are set for individual nodes with `style`.

```mermaid
flowchart TD
    A[Order received] --> B{In stock}
    B -->|Yes| C[Confirm order]
    B -->|No| D[Schedule production]

    style A fill:#DBEAFE,stroke:#2563EB,color:#172554
    style B fill:#FEF3C7,stroke:#D97706,color:#422006
    style C fill:#DCFCE7,stroke:#16A34A,color:#14532D
    style D fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D
```

`TD` means top-down direction. For left-to-right direction, use `LR`.

### Flowchart with Subgraphs

Two subgraphs with the direction `TB` inside a left-to-right graph. Colors are set with `classDef` and `style`.

```mermaid
flowchart LR
    subgraph subgraph1
        direction TB
        top1[top] --> bottom1[bottom]
    end
    subgraph subgraph2
        direction TB
        top2[top] --> bottom2[bottom]
    end

    A:::myStyle --> B
    %% These subgraphs are identical, except for the links to them:

    %% Link *to* subgraph1: subgraph1 direction is maintained
    outside --> subgraph1
    %% Link *within* subgraph2:
    %% subgraph2 inherits the direction of the top-level graph (LR)
    outside ---> top2

    classDef myStyle fill:#FEE2E2,stroke:#DC2626,stroke-width:4px,color:#7F1D1D
    classDef blueNode fill:#DBEAFE,stroke:#2563EB,color:#172554
    classDef greenNode fill:#DCFCE7,stroke:#16A34A,color:#14532D
    class top1,bottom1 blueNode
    class top2,bottom2 greenNode
    style subgraph1 fill:#EFF6FF,stroke:#2563EB
    style subgraph2 fill:#F0FDF4,stroke:#16A34A
```

---

## 2. Sequence Diagram — `sequenceDiagram`

Example of a client interacting with systems. Colored `box` blocks group the participants. The DEV, TEST and PROD environments are often marked blue, yellow and red respectively, although there is no single mandatory standard.

```mermaid
%%{init: {'theme':'base','themeVariables': {'actorBkg':'rgb(219,234,254)','actorBorder':'rgb(37,99,235)','actorTextColor':'rgb(23,37,84)','actorLineColor':'rgb(37,99,235)','signalColor':'rgb(23,37,84)','signalTextColor':'rgb(23,37,84)','labelBoxBkgColor':'rgb(254,243,199)','labelBoxBorderColor':'rgb(217,119,6)','labelTextColor':'rgb(66,32,6)','noteBkgColor':'rgb(254,243,199)','noteBorderColor':'rgb(217,119,6)','noteTextColor':'rgb(66,32,6)','activationBkgColor':'rgb(220,252,231)','activationBorderColor':'rgb(22,163,74)'}}}%%
sequenceDiagram
    box rgb(219, 234, 254) DEV
        participant DevApp as DEV Application
    end
    box rgb(254, 243, 199) TEST
        participant TestApp as TEST Application
    end
    box rgb(254, 226, 226) PROD
        participant ProdApp as PROD Application
    end

    rect 
        DevApp->>TestApp: Pass build to testing
    end
    rect
        TestApp-->>DevApp: Return test results
    end
    rect 
        TestApp->>ProdApp: Deploy approved release
    end
```

Group colors are set with `rgb(...)`. You can also use `rgba(...)` if the viewer supports transparency. `box` colors apply to groups of participants. They do not set an arbitrary separate color for each participant.

### Sequence Diagram with Groups and Nested Blocks

Participants in colored `box` groups, and nested `rect` blocks with notes and activations.

```mermaid
%%{init: {'theme':'base','themeVariables': {'actorBkg':'rgb(219,234,254)','actorBorder':'rgb(37,99,235)','actorTextColor':'rgb(23,37,84)','actorLineColor':'rgb(37,99,235)','signalColor':'rgb(23,37,84)','signalTextColor':'rgb(23,37,84)','labelBoxBkgColor':'rgb(254,243,199)','labelBoxBorderColor':'rgb(217,119,6)','labelTextColor':'rgb(66,32,6)','noteBkgColor':'rgb(254,243,199)','noteBorderColor':'rgb(217,119,6)','noteTextColor':'rgb(66,32,6)','activationBkgColor':'rgb(220,252,231)','activationBorderColor':'rgb(22,163,74)'}}}%%
sequenceDiagram
    box rgb(219, 234, 254) Alice & John
    participant A
    participant J
    end
    box rgb(243, 232, 255) Another Group
    participant B
    participant C
    end
    A->>J: Hello John, how are you?
    J->>A: Great!
    A->>B: Hello Bob, how is Charley?
    B->>C: Hello Charley, how are you?
```

```mermaid
%%{init: {'theme':'base','themeVariables': {'actorBkg':'rgb(219,234,254)','actorBorder':'rgb(37,99,235)','actorTextColor':'rgb(23,37,84)','actorLineColor':'rgb(37,99,235)','signalColor':'rgb(23,37,84)','signalTextColor':'rgb(23,37,84)','labelBoxBkgColor':'rgb(254,243,199)','labelBoxBorderColor':'rgb(217,119,6)','labelTextColor':'rgb(66,32,6)','noteBkgColor':'rgb(254,243,199)','noteBorderColor':'rgb(217,119,6)','noteTextColor':'rgb(66,32,6)','activationBkgColor':'rgb(220,252,231)','activationBorderColor':'rgb(22,163,74)'}}}%%
sequenceDiagram
    participant Alice
    participant John

    rect rgb(219, 234, 254)
    note right of Alice: Alice calls John.
    Alice->>+John: Hello John, how are you?
    rect rgb(243, 232, 255)
    Alice->>+John: John, can you hear me?
    John-->>-Alice: Hi Alice, I can hear you!
    end
    John-->>-Alice: I feel great!
    end
    Alice ->>+ John: Did you want to go to the game tonight?
    John -->>- Alice: Yeah! See you there.
```

---

## 3. Class Diagram — `classDiagram`

Example with a base class and three subclasses. Each class has its own color set with `style`.

```mermaid
classDiagram
    note "From Duck till Zebra"
    Animal <|-- Duck
    note for Duck "can fly<br>can swim<br>can dive<br>can help in debugging"
    Animal <|-- Fish
    Animal <|-- Zebra
    Animal : +int age
    Animal : +String gender
    Animal: +isMammal()
    Animal: +mate()
    class Duck{
        +String beakColor
        +swim()
        +quack()
    }
    class Fish{
        -int sizeInFeet
        -canEat()
    }
    class Zebra{
        +bool is_wild
        +run()
    }

    %% Set colors for each class
    style Animal fill:#E1F5FE,stroke:#0288D1,stroke-width:2px,color:#01579B
    style Duck fill:#FFF9C4,stroke:#FBC02D,stroke-width:2px,color:#F57F17
    style Fish fill:#E8F5E9,stroke:#388E3C,stroke-width:2px,color:#1B5E20
    style Zebra fill:#F3E5F5,stroke:#7B1FA2,stroke-width:2px,color:#4A148C
```

---

## 4. State Diagram — `stateDiagram-v2`

Example of an order life cycle. The states are colored by meaning: new, under review, successfully completed or rejected.

```mermaid
stateDiagram-v2
    [*] --> Created
    Created --> UnderReview
    UnderReview --> Confirmed : data is correct
    UnderReview --> Rejected : error found
    Confirmed --> Completed
    Completed --> [*]

    classDef newState fill:#DBEAFE,stroke:#2563EB,color:#172554
    classDef reviewState fill:#FEF3C7,stroke:#D97706,color:#422006
    classDef successState fill:#DCFCE7,stroke:#16A34A,color:#14532D
    classDef errorState fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D

    class Created newState
    class UnderReview reviewState
    class Confirmed,Completed successState
    class Rejected errorState
```

`[*]` marks the start or end state. Support for individual state styles depends on the Mermaid version and the viewer.

### State Diagram with Composite State

Example of a publishing flow with a composite state `Review`. Colors are set with `classDef`.

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Submitted : submit

    state Review {
        [*] --> Screening
        Screening --> Decision
    }

    Submitted --> Review
    Review --> Published : approved
    Review --> Draft : rejected
    Published --> [*]

    classDef draftState fill:#DBEAFE,stroke:#2563EB,color:#172554
    classDef reviewState fill:#FEF3C7,stroke:#D97706,color:#422006
    classDef successState fill:#DCFCE7,stroke:#16A34A,color:#14532D

    class Draft draftState
    class Review reviewState
    class Published successState
```

A second example with accessibility title, italic text and a bold red error state:

```mermaid
stateDiagram-v2
    direction TB

    accTitle: This is the accessible title
    accDescr: This is an accessible description

    classDef notMoving fill:#DBEAFE,stroke:#2563EB,color:#172554
    classDef movement font-style:italic,fill:#FEF3C7,stroke:#D97706,color:#422006
    classDef badBadEvent fill:#DC2626,color:white,font-weight:bold,stroke-width:2px,stroke:#7F1D1D

    [*] --> Still
    Still --> [*]
    Still --> Moving
    Moving --> Still
    Moving --> Crash
    Crash --> [*]

    class Still notMoving
    class Moving movement
    class Crash badBadEvent
```

---

## 5. ER Diagram — `erDiagram`

Example of a data model for customers, orders and order items. Entity colors are set through the diagram theme. The exact options can differ between viewers.

```mermaid
%%{init: {'theme':'base','themeVariables': {'primaryColor':'#DBEAFE','primaryBorderColor':'#2563EB','primaryTextColor':'#172554','lineColor':'#64748B'}}}%%
erDiagram
    CUSTOMER:::cust ||--o{ ORDER : places
    ORDER:::ord ||--|{ ITEM : contains

    CUSTOMER {
        int number
        string name
    }

    ORDER {
        int number
        date date
    }

    ITEM:::item {
        int sku
        int quantity
    }

    classDef cust fill:#d00,stroke:#d00
    classDef ord fill:#0dd,stroke:#0dd
    classDef item fill:#dd0,stroke:#dd0
```

For example, `||--o{` marks a one-to-many relation.

### ER Diagram with Attributes and Keys

Example with primary keys `PK`, foreign keys `FK`, unique keys `UK` and comments. Entity colors are set with `classDef` and `:::`.

```mermaid
erDiagram
    CAR:::blue ||--o{ NAMED-DRIVER : allows
    CAR {
        string registrationNumber PK
        string make
        string model
        string[] parts
    }
    PERSON:::green ||--o{ NAMED-DRIVER : is
    PERSON {
        string driversLicense PK "The license #"
        string(99) firstName "Only 99 characters are allowed"
        string lastName
        string phone UK
        int age
    }
    NAMED-DRIVER:::yellow {
        string carRegistrationNumber PK, FK
        string driverLicence PK, FK
    }
    MANUFACTURER:::purple ||--o{ CAR : makes

    classDef blue fill:#DBEAFE,stroke:#2563EB,color:#172554
    classDef green fill:#DCFCE7,stroke:#16A34A,color:#14532D
    classDef yellow fill:#FEF3C7,stroke:#D97706,color:#422006
    classDef purple fill:#F3E8FF,stroke:#9333EA,color:#3B0764
```

---

## 6. Gantt Chart — `gantt`

Example of an ERP implementation plan. In the theme you can set the colors of normal, active, completed and critical tasks.

```mermaid
%%{init: {'theme':'base','themeVariables': {'taskBkgColor':'#DBEAFE','taskTextColor':'#172554','activeTaskBkgColor':'#FEF3C7','activeTaskBorderColor':'#D97706','doneTaskBkgColor':'#DCFCE7','doneTaskBorderColor':'#16A34A','critBkgColor':'#FEE2E2','critBorderColor':'#DC2626','gridColor':'#CBD5E1'}}}%%
gantt
    title ERP Implementation
    dateFormat YYYY-MM-DD

    section Preparation
    Requirements gathering :done, a1, 2026-10-01, 10d
    Design :active, a2, after a1, 7d

    section Implementation
    System configuration :crit, b1, after a2, 14d
    Testing :b2, after b1, 7d
```

You can bind a task to a date or put it after another task with `after`. The supported color options can depend on the Mermaid version.

### Gantt Chart with Sections

Example with completed, active, future and critical tasks, a milestone and several sections. The colors are set in the theme.

```mermaid
%%{init: {'theme':'base','themeVariables': {'taskBkgColor':'#DBEAFE','taskBorderColor':'#2563EB','taskTextColor':'#172554','activeTaskBkgColor':'#FEF3C7','activeTaskBorderColor':'#D97706','doneTaskBkgColor':'#DCFCE7','doneTaskBorderColor':'#16A34A','critBkgColor':'#FEE2E2','critBorderColor':'#DC2626','sectionBkgColor':'#EFF6FF','altSectionBkgColor':'#F0FDF4','gridColor':'#CBD5E1'}}}%%
gantt
    dateFormat  YYYY-MM-DD
    title       Adding GANTT diagram functionality to mermaid
    excludes    weekends
    %% (`excludes` accepts specific dates in YYYY-MM-DD format, days of the week ("sunday") or "weekends", but not the word "weekdays".)

    section A section
    Completed task            :done,    des1, 2014-01-06,2014-01-08
    Active task               :active,  des2, 2014-01-09, 3d
    Future task               :         des3, after des2, 5d
    Future task2              :         des4, after des3, 5d

    section Critical tasks
    Completed task in the critical line :crit, done, 2014-01-06,24h
    Implement parser and jison          :crit, done, after des1, 2d
    Create tests for parser             :crit, active, 3d
    Future task in critical line        :crit, 5d
    Create tests for renderer           :2d
    Add to mermaid                      :until isadded
    Functionality added                 :milestone, isadded, 2014-01-25, 0d

    section Documentation
    Describe gantt syntax               :active, a1, after des1, 3d
    Add gantt diagram to demo page      :after a1  , 20h
    Add another diagram to demo page    :doc1, after a1  , 48h

    section Last section
    Describe gantt syntax               :after doc1, 3d
    Add gantt diagram to demo page      :20h
    Add another diagram to demo page    :48h
```

---

## 7. Pie Chart — `pie`

Example of a distribution of requests. Segment colors are set with the theme variables `pie1`, `pie2` and so on.

```mermaid
%%{init: {'theme':'base','themeVariables': {'pie1':'#2563EB','pie2':'#16A34A','pie3':'#F59E0B','pie4':'#DC2626','pieTitleTextColor':'#172554','pieSectionTextColor':'#FFFFFF'}}}%%
pie title Request Distribution
    "ERP Support" : 45
    "Infrastructure" : 30
    "PLM" : 25
```

The numbers after the colon set the segment values. Colors are assigned in order from the palette.

---

## 8. User Journey Diagram — `journey`

Example of a customer journey when ordering equipment. You can set the colors with theme variables, if the Mermaid version in the viewer supports them.

```mermaid
%%{init: {'theme':'base','themeVariables': {'taskBkgColor':'#DBEAFE','taskBorderColor':'#2563EB','taskTextColor':'#172554','activeTaskBkgColor':'#DCFCE7','activeTaskBorderColor':'#16A34A','sectionBkgColor':'#EFF6FF','altSectionBkgColor':'#F0FDF4','gridColor':'#94A3B8'}}}%%
journey
    title Customer Journey When Ordering Equipment
    section Selection
      Studies the catalog: 4: Customer
      Compares models: 3: Customer
    section Order
      Submits a request: 5: Customer
      Receives confirmation: 4: Customer, ERP
    section Delivery
      Tracks the order: 3: Customer
      Receives the equipment: 5: Customer
```

Scores are usually set on a scale from 1 to 5. After the score you can list the participants of the step.

---

## 9. Requirement Diagram — `requirementDiagram`

Example of requirements, elements and their relations. Colors are set with `classDef` and `:::`.

```mermaid
requirementDiagram
    requirement checkout_req:::blue {
        id: 1
        text: Orders must be payable online.
        risk: high
        verifymethod: test
    }

    functionalRequirement payment_req:::yellow {
        id: 1.1
        text: Card payments must be authorised.
        risk: medium
        verifymethod: test
    }

    functionalRequirement security_req:::red {
        id: 1.2
        text: Payment data must be encrypted via SSL/TLS.
        risk: low
        verifymethod: inspection
    }

    element checkout_service:::green {
        type: service
    }

    element payment_gateway:::purple {
        type: external_api
    }

    checkout_req - contains -> payment_req
    checkout_req - contains -> security_req
    checkout_service - satisfies -> payment_req
    payment_gateway - satisfies -> security_req

    classDef blue fill:#DBEAFE,stroke:#2563EB,stroke-width:2px,color:#172554
    classDef yellow fill:#FEF3C7,stroke:#D97706,stroke-width:2px,color:#422006
    classDef red fill:#FEE2E2,stroke:#DC2626,stroke-width:2px,color:#7F1D1D
    classDef green fill:#DCFCE7,stroke:#16A34A,stroke-width:2px,color:#14532D
    classDef purple fill:#F3E8FF,stroke:#9333EA,stroke-width:2px,color:#3B0764
```

---

## 10. Git Graph — `gitGraph`

Example of branches, merges and a cherry-pick. Branch colors are set with the theme variables `git0`, `git1` and so on.

```mermaid
%%{init: {'theme':'base','themeVariables': {'git0':'#2563EB','git1':'#16A34A','git2':'#D97706','git3':'#DC2626','gitBranchLabel0':'#FFFFFF','gitBranchLabel1':'#FFFFFF','gitBranchLabel2':'#FFFFFF','gitBranchLabel3':'#FFFFFF','commitLabelColor':'#172554','commitLabelBackground':'#DBEAFE'}}}%%
gitGraph
    commit id: "ZERO"
    branch develop
    branch release
    commit id:"A"
    checkout main
    commit id:"ONE"
    checkout develop
    commit id:"B"
    checkout main
    merge develop id:"MERGE"
    commit id:"TWO"
    checkout release
    cherry-pick id:"MERGE" parent:"B"
    commit id:"THREE"
    checkout develop
    commit id:"C"
```

---

## 11. Timeline — `timeline`

Example of a history timeline. Section colors are set with the theme variables `cScale0`, `cScale1` and so on.

```mermaid
%%{init: {'theme':'base','themeVariables': {'cScale0':'#DBEAFE','cScale1':'#FEF3C7','cScale2':'#DCFCE7','cScale3':'#FEE2E2','cScale4':'#F3E8FF','cScaleLabel0':'#172554','cScaleLabel1':'#422006','cScaleLabel2':'#14532D','cScaleLabel3':'#7F1D1D','cScaleLabel4':'#3B0764'}}}%%
timeline
    title History of Social Media Platform
    2002 : LinkedIn
    2004 : Facebook
         : Google
    2005 : YouTube
    2006 : Twitter
```

---

## 12. Quadrant Chart — `quadrantChart`

Example of campaign priorities. The four quadrant colors, the points and the text colors are set with theme variables.

```mermaid
%%{init: {'theme':'base','themeVariables': {'quadrant1Fill':'#DCFCE7','quadrant2Fill':'#DBEAFE','quadrant3Fill':'#FEE2E2','quadrant4Fill':'#FEF3C7','quadrant1TextFill':'#14532D','quadrant2TextFill':'#172554','quadrant3TextFill':'#7F1D1D','quadrant4TextFill':'#422006','quadrantPointFill':'#2563EB','quadrantPointTextFill':'#172554','quadrantXAxisTextFill':'#172554','quadrantYAxisTextFill':'#172554','quadrantTitleFill':'#172554','quadrantInternalBorderStrokeFill':'#64748B','quadrantExternalBorderStrokeFill':'#64748B'}}}%%
quadrantChart
    title Reach and engagement of campaigns
    x-axis Low Reach --> High Reach
    y-axis Low Engagement --> High Engagement
    quadrant-1 We should expand
    quadrant-2 Need to promote
    quadrant-3 Re-evaluate
    quadrant-4 May be improved
    Campaign A: [0.3, 0.6]
    Campaign B: [0.45, 0.23]
    Campaign C: [0.57, 0.69]
    Campaign D: [0.78, 0.34]
    Campaign E: [0.40, 0.34]
```

Points use values from 0 to 1 on both axes.

---

## 13. C4 Diagram — `C4Context`

Example of a system context diagram. Colors are set for each element and relation with `UpdateElementStyle` and `UpdateRelStyle`.

```mermaid
C4Context
    title System Context diagram for Internet Banking System

    Person(customer, "Customer", "A customer of the bank")
    System(banking, "Internet Banking System", "Lets customers view accounts and make payments")
    System_Ext(mail, "E-mail System", "The internal e-mail system")

    Rel(customer, banking, "Uses")
    Rel(banking, mail, "Sends e-mails using")

    UpdateElementStyle(customer, $fontColor="#172554", $bgColor="#DBEAFE", $borderColor="#2563EB")
    UpdateElementStyle(banking, $fontColor="#14532D", $bgColor="#DCFCE7", $borderColor="#16A34A")
    UpdateElementStyle(mail, $fontColor="#422006", $bgColor="#FEF3C7", $borderColor="#D97706")
    UpdateRelStyle(customer, banking, $textColor="#172554", $lineColor="#2563EB")
    UpdateRelStyle(banking, mail, $textColor="#422006", $lineColor="#D97706")
```

The same macros are used in `C4Container`, `C4Component`, `C4Dynamic` and `C4Deployment`.

---

## 14. Mindmap — `mindmap`

Example of a project plan. Branch colors are set with the theme variables `cScale0`, `cScale1` and so on.

```mermaid
%%{init: {'theme':'base','themeVariables': {'cScale0':'#DBEAFE','cScale1':'#FEF3C7','cScale2':'#DCFCE7','cScale3':'#FEE2E2','cScale4':'#F3E8FF','cScaleLabel0':'#172554','cScaleLabel1':'#422006','cScaleLabel2':'#14532D','cScaleLabel3':'#7F1D1D','cScaleLabel4':'#3B0764','lineColor':'#64748B'}}}%%
mindmap
  root((ERP project))
    Planning
      Requirements
      Budget
    Implementation
      Configuration
      Data migration
    Testing
      Unit tests
      User acceptance
    Support
      Training
      Documentation
```

Indentation sets the level of each node.

---

## 15. Sankey — `sankey-beta`

Example of a flow of requests between teams. Each node gets its own color from the built-in palette. Link colors follow the source node by default.

```mermaid
sankey-beta

Support,ERP,45
Support,PLM,25
Support,Infrastructure,30
ERP,Resolved,35
ERP,Escalated,10
PLM,Resolved,20
PLM,Escalated,5
Infrastructure,Resolved,25
Infrastructure,Escalated,5
```

Each line is `source,target,value`. Keep the empty line after `sankey-beta`.

---

## 16. XY Chart — `xychart-beta`

Example of monthly revenue with a bar series and a line series. Series colors are set with `plotColorPalette`.

```mermaid
%%{init: {'theme':'base','themeVariables': {'xyChart': {'backgroundColor':'#FFFFFF','titleColor':'#172554','xAxisLabelColor':'#172554','xAxisTitleColor':'#172554','xAxisTickColor':'#64748B','xAxisLineColor':'#64748B','yAxisLabelColor':'#172554','yAxisTitleColor':'#172554','yAxisTickColor':'#64748B','yAxisLineColor':'#64748B','plotColorPalette':'#2563EB, #DC2626'}}}}%%
xychart-beta
    title "Sales Revenue"
    x-axis [jan, feb, mar, apr, may, jun]
    y-axis "Revenue (USD)" 0 --> 12000
    bar [5000, 6000, 7500, 8200, 9500, 10500]
    line [5000, 6000, 7500, 8200, 9500, 10500]
```

The first color in `plotColorPalette` is used for the first series, the second color for the second series.

---

## 17. Block Diagram — `block-beta`

Example of an application stack. Block colors are set with `style`.

```mermaid
block-beta
    columns 3
    A["Frontend"] B["API"] C["Database"]
    D["Browser"]:1 E["Application server"]:1 F["Storage"]:1
    A --> B
    B --> C
    D --> A
    E --> B
    F --> C

    style A fill:#DBEAFE,stroke:#2563EB,color:#172554
    style B fill:#FEF3C7,stroke:#D97706,color:#422006
    style C fill:#DCFCE7,stroke:#16A34A,color:#14532D
    style D fill:#F3E8FF,stroke:#9333EA,color:#3B0764
    style E fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D
    style F fill:#F3E8FF,stroke:#9333EA,color:#3B0764
```

`columns 3` sets the number of columns in the grid.

---

## 18. Packet — `packet-beta`

Example of the start of a TCP header. Colors are set with `themeCSS`, because the theme variables do not change the packet blocks.

```mermaid
%%{init: {'theme':'base','themeCSS':'.packetBlock{fill:#DBEAFE !important;stroke:#2563EB !important} .packetLabel{fill:#172554 !important} .packetByte.start{fill:#2563EB !important} .packetByte.end{fill:#DC2626 !important} .packetTitle{fill:#172554 !important}'}}%%
packet-beta
    title TCP Packet
    0-15: "Source Port"
    16-31: "Destination Port"
    32-63: "Sequence Number"
    64-95: "Acknowledgment Number"
    96-99: "Data Offset"
    100-105: "Reserved"
    106-111: "Flags"
    112-127: "Window"
```

Each line sets a range of bits and the name of the field.

---

## 19. Kanban — `kanban`

Example of a task board. Column colors are set with `themeCSS`, because the theme variables do not change the kanban columns.

```mermaid
%%{init: {'theme':'base','themeCSS':'.section-1 rect{fill:#DBEAFE !important;stroke:#2563EB !important} .section-2 rect{fill:#FEF3C7 !important;stroke:#D97706 !important} .section-3 rect{fill:#DCFCE7 !important;stroke:#16A34A !important} .node rect{fill:#FFFFFF !important;stroke:#64748B !important}'}}%%
kanban
  todo[To Do]
    t1[Collect requirements]
    t2[Prepare test plan]
  doing[In Progress]
    t3[Configure workflow]
  done[Done]
    t4[Install test system]
    t5[Update diagram examples]
```

Columns are on the first level. Tasks are indented below a column.

---

## 20. Architecture — `architecture-beta`

Example of a small cloud system. Group, service and link colors come from the theme. Colors of the elements are set with theme variables.

```mermaid
%%{init: {'theme':'base','themeVariables': {'archEdgeColor':'#2563EB','archEdgeArrowColor':'#2563EB','archEdgeWidth':'3','archGroupBorderColor':'#16A34A','archGroupBorderWidth':'2px'}}}%%
architecture-beta
    group api(cloud)[API]

    service db(database)[Database] in api
    service disk(disk)[Storage] in api
    service server(server)[Server] in api

    db:L -- R:server
    disk:T -- B:server
```

The icons `cloud`, `database`, `disk`, `internet` and `server` are built in.

---

## Recommended DEV / TEST / PROD Environment Palette

There is no mandatory color standard. A practical option for documentation:

| Environment | Color | HEX | Meaning |
|---|---|---|---|
| DEV | Blue | `#DBEAFE` | Development |
| TEST | Yellow | `#FEF3C7` | Verification and attention |
| PROD | Red | `#FEE2E2` | Critical production environment |

Some teams use green for PROD to mark a working or successful environment. The most important thing is to choose one option and apply it consistently in all diagrams.

## Short List of Types

- `flowchart` — flowcharts
- `sequenceDiagram` — sequence diagrams
- `classDiagram` — class diagrams
- `stateDiagram-v2` — state diagrams
- `erDiagram` — ER diagrams
- `gantt` — Gantt charts
- `pie` — pie charts
- `journey` — user journey diagrams
- `flowchart LR` — flowcharts with subgraphs
- `requirementDiagram` — requirement diagrams
- `gitGraph` — Git graphs
- `timeline` — timelines
- `quadrantChart` — quadrant charts
- `C4Context` — C4 diagrams
- `mindmap` — mind maps
- `sankey-beta` — Sankey diagrams
- `xychart-beta` — XY charts
- `block-beta` — block diagrams
- `packet-beta` — packet diagrams
- `kanban` — kanban boards
- `architecture-beta` — architecture diagrams

> **Compatibility note:** Mermaid syntax and styling options can differ depending on the version and the Markdown viewer. If some colors do not display, check that your editor supports Mermaid and the specific styling type.
