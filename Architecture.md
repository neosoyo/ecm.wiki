# Welcome to the ECM project!

ECM is an championship manager aimed to provide a safe and reliable way to control and register Engineering Contest, i.e: Spaghetti Bridge Contest, AeroDesign, Baja, Formula SAE and so on. 

# System architecture overview

The diagram below conceptualizes a Round based competition: 

```mermaid
flowchart TD;
 Competitors --> Team;
 Thing["The Thing to be evaluated"] --> Team;
 Team --> Round;
 Round --> Process1["Process _1_
 Evaluation"];
 Volunteer1["Volunteer 1"] --> Process1;
 Volunteer2["Volunteer 2"] --> Process2;
 Volunteern["`Volunteer _n_`"] --> Processn;
 check1["Checklists, tests and guidance"] --> Process1;
 check1 --> Process2;
 check1 --> Processn;
 Process1 --> Process2["..."]
 Process2 --> Processn["`Process _n_
 Evaluation`"];
 Processn --> ranking["Ranking Team"];
 eval["The score algorithm"] --> ranking;
 ranking --> roundFinish{{"All teams done?"}};
 roundFinish -- No --> Team;
 roundFinish -- Yes --> Round;
 roundFinish -- All rounds completed --> score["THE SCORE"]
```


