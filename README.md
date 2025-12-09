```mermaid
graph TD
    subgraph User_Layer ["1. User Experience Layer (Frontend)"]
        A[User] -->|Types message| B(Next.js Chat Interface);
    end

    subgraph API_Layer ["2. API Gateway Layer (Backend)"]
        B -->|Sends HTTP POST Request| C{FastAPI Backend};
    end

    subgraph Brain_Layer ["3. The Agentic 'Brain' Layer (CrewAI/LangChain)"]
        C -->|Triggers Workflow| D[Orchestrator / Manager];
        
        D -->|Step 3a: Classify Intent| E("Router Agent\n(The Receptionist)");

        E --"If intent needs rules"--> F("RAG Agent\n(The Librarian)");
        
        subgraph Data_Layer ["4. Knowledge & External Systems"]
             F --"Semantic Search Query"--> G[(Weaviate Vector DB)];
             G --"Retrieved Policy Docs"--> F;
        end

        F --"Passes relevant rules"--> H("Form/Action Agent\n(The Clerk)");
        E --"If intent is just filling form"--> H;

        H -->|Step 3b: Validate inputs & create JSON| H;
        
        H ==>"Step 3c: Submit Final Application"==> I[External Legacy Gov API];
    end
    
    subgraph Response_Flow ["Response Path"]
        I --"Success/Failure Confirmation"--> H;
        H -->|Generate Final Answer| D;
        D -->|Return Response| C;
        C -->|JSON Response| B;
        B -->|Displays Answer| A;
    end

    style G fill:#f9f,stroke:#333,stroke-width:2px
    style I fill:#ccf,stroke:#333,stroke-width:2px
