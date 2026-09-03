# System architecture overview

The diagram below conceptualizes a Round based competition workflow: 

```mermaid
flowchart TD
    subgraph Input["1. Inputs"]
        Competitors["Competitors"]
        Thing["The Thing to be evaluated"]
        Team["Team"]
        Competitors --> Team
        Thing --> Team
    end

    subgraph RoundFlow["2. Rounds & processes"]
        Round["Round"]
        P1["Process 1"]
        P2["Process 2"]
        Pn["Process n"]
        Round --> P1
        P1 --> P2
        P2 --> Pn
    end

    Team --> Round

    subgraph People["3. Volunteers"]
        V1["Volunteer 1"]
        V2["Volunteer 2"]
        Vn["Volunteer n"]
    end
    V1 --> P1
    V2 --> P2
    Vn --> Pn

    subgraph Checklist["4. Checklists & score types"]
        CL["Checklists (JSON Schema)"]
        ST["Score Types (name, type, unit)"]
        CST["checklist_score_types"]
        CL <--> CST
        ST <--> CST
    end
    CL --> P1
    CL --> P2
    CL --> Pn

    subgraph Exec["5. Execution monitoring"]
        PE["process_executions (status)"]
        TR["team_rounds (status)"]
    end
    P1 --> PE
    P2 --> PE
    Pn --> PE
    TR --> PE

    subgraph Score["6. Scoring & ranking"]
        S["Scores (typed value)"]
        R["Ranking Team"]
        ALG["Score Algorithm"]
        F["THE SCORE"]
    end
    PE --> S
    ST --> S
    S --> R
    ALG --> R

    R --> D{{"All teams done?"}}
    D -- "No" --> Team
    D -- "Yes" --> Round
    D -- "All rounds completed" --> F
```
Process execution state machine
```mermaid
stateDiagram-v2
    [*] --> queued
    queued --> ready : earlier processes completed
    ready --> in_progress : volunteer starts
    in_progress --> completed : score submitted
    in_progress --> ready : reopened
    completed --> [*]
```