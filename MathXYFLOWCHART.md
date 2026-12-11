```mermaid
flowchart TD
    Start(["Student opens MathXY Dashboard"]) --> LoadCheck{"Load saved topic?"}

    subgraph Entry ["Topic & Track Selection (Nested Decision)"]
        direction TB
        LoadCheck -->|Yes| HasSave{"Saved file found?"}
        HasSave -->|Yes| LoadFile[("Load saved topic & past Q&A from local file")]
        HasSave -->|No| SearchInput[/"Enter topic or math problem in search bar"/]
        LoadCheck -->|No| SearchInput

        SearchInput --> Topic{"Topic area?"}
        Topic -->|Algebra| Alg["Load Algebra track: Equations, Factoring, Simplification"]
        Topic -->|Geometry| Geo["Load Geometry track: Area, Distance, Angles"]
    end

    LoadFile --> Mode{"Select dashboard option"}
    Alg --> Mode
    Geo --> Mode

    subgraph StudyMode ["Dashboard Learning Modes (Nested Geometry Check)"]
        direction TB
        Mode -->|Description & Equations| Overview["AI generates topic overview & key formulas"]
        Overview --> DisplayNotes[/"Display descriptions and equations"/]

        Mode -->|Solve Custom Problem| SolveAI["AI parses & solves custom problem step-by-step"]
        SolveAI --> DisplaySteps[/"Display step-by-step solution"/]
        DisplaySteps --> GeoCheck{"Is it Geometry?"}
        GeoCheck -->|Yes| PlotGraph[/"Render matplotlib visual diagram"/]
        GeoCheck -->|No| ModeDone["Ready for chat or practice"]
        PlotGraph --> ModeDone
        DisplayNotes --> ModeDone
    end

    ModeDone --> ChatCheck{"Use side AI chat log?"}

    subgraph ChatLoop ["Interactive Side AI Chat"]
        direction TB
        ChatCheck -->|Yes| ChatInput[/"Input follow-up question in AI chat prompt"/]
        ChatInput --> ChatReply[/"Display AI chat explanation"/]
        ChatReply --> MoreChat{"Ask another chat question?"}
        MoreChat -->|Yes| ChatInput
        MoreChat -->|No| PracticePrompt{"Ready for practice?"}
    end

    ChatCheck -->|No| PracticePrompt
    Mode -->|Practice Problems| GenPractice

    PracticePrompt -->|No| SaveCheck
    PracticePrompt -->|Yes| GenPractice["AI generates practice problems for current topic"]

    subgraph PracticeLoop ["Practice & Mastery Loop (Nested Decisions)"]
        direction TB
        GenPractice --> StudentWork[/"Student submits answers"/]
        StudentWork --> AICheck["AI evaluates answers & identifies steps"]
        AICheck --> IsCorrect{"Are answers correct?"}

        IsCorrect -->|Incorrect| Hint["Flag specific error & provide targeted hint"]
        Hint --> StudentWork

        IsCorrect -->|Correct| FullSol[/"Display full step-by-step solution"/]
        FullSol --> Mastery{"Mastery criteria met?"}
        Mastery -->|No| GenPractice
    end

    Mastery -->|Yes| Report[/"Display topic summary & mastery report"/]
    Report --> SaveCheck{"Save progress to local file system?"}

    SaveCheck -->|Yes| SaveFile[("Write session history & report to local file")]
    SaveCheck -->|No| Another{"Explore another topic?"}
    SaveFile --> Another

    Another -->|Yes| SearchInput
    Another -->|No| End(["Session complete"])
