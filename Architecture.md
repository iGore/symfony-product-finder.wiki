System Architecture
```mermaid
graph TB
    subgraph UIs["User Interfaces"]
        CLI[TestSearchCommand]
        WEB[ProductFinderController]
    end
    subgraph SL["Service Layer"]
        SI[SearchServiceInterface]
        OSS[OpenAISearchService]
        PI[PromptServiceInterface]
        PS[PromptService]
        VS[VectorStoreService]
    end
    subgraph CFG["Configuration"]
        SVC[services.yaml]
        PROMPTS[prompts.yaml]
        ENV[.env]
    end
    subgraph EXT["External APIs"]
        OPENAI[OpenAI Chat API]
        VECTOR[Vector Database]
    end
    subgraph DP["Data Processing"]
        FILTER["Distance Filter ≤ 0.5"]
        PROMPT_ENGINE["Prompt Template Engine"]
    end
    CLI --> SI
    WEB --> SI
    CLI --> PI
    WEB --> PI
    SI -.-> OSS
    PI -.-> PS
    OSS --> OPENAI
    OSS --> FILTER
    PS --> PROMPTS
    PS --> PROMPT_ENGINE
    CLI --> VS
    WEB --> VS
    VS --> VECTOR
    SVC --> OSS
    SVC --> PS
    ENV --> OSS
    PROMPTS --> PS
    FILTER --> PROMPT_ENGINE
    PROMPT_ENGINE --> OPENAI
```


Search Flow Sequence
```mermaid
sequenceDiagram
    participant U as User
    participant C as Controller/Command
    participant VS as VectorStoreService
    participant F as Distance Filter
    participant PS as PromptService
    participant OSS as OpenAISearchService
    participant API as OpenAI API
    
    U->>C: Search Query
    C->>VS: findSimilar(query, limit=3)
    VS-->>C: Raw Results
    
    C->>F: Filter by distance ≤ 0.5
    F-->>C: Filtered Results
    
    alt No Results After Filter
        C-->>U: "No relevant products found"
    else Results Found
        C->>PS: getPrompt('system_prompt')
        PS-->>C: System Prompt
        
        C->>PS: getPrompt('user_message_template', params)
        PS-->>C: User Message with Products
        
        C->>OSS: generateChatCompletion(messages)
        OSS->>API: Chat Completion Request
        API-->>OSS: AI Response
        OSS-->>C: Recommendation Text
        
        C-->>U: Products Table + AI Recommendation
    end
```