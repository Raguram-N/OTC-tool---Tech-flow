````mermaid
flowchart TD
    %% Frontend Top
    subgraph FT ["Frontend"]
        A["Upload Document"]
    end

    %% Main Backend
    subgraph BE ["Backend System"]
        direction TB
        
        B["Text Extraction &<br/>Clean Up"] --> C
        
        %% AI Layer
        subgraph AI ["<br/><b>AI & Memory Layer</b><br/>&nbsp;"]
            direction TB
            C["Secured Inputs with<br/>Customized Prompts"] --> D[["AI Layer"]]
            D --> E[("Internal Storage")]
        end
        
        D --> F
        
        %% Logic Layer
        subgraph LOGIC ["<br/><b>Logic Engine</b><br/>&nbsp;"]
            direction TB
            G["External Market Data"] --> F["Internal Rule Engine"]
        end
        
        F --> H["Output Clean Up & Format"]
    end

    %% Frontend Bottom
    subgraph FB ["<br/><b>Frontend</b><br/>&nbsp;"]
        I["Results Dashboard"]
    end

    %% Main Flow Connections
    A ==> B
    H ==> I

    %% Classic Styling
    style BE fill:none,stroke:#000,stroke-width:2px,stroke-dasharray: 5 5
    style AI fill:none,stroke:#000,stroke-width:1px
    style LOGIC fill:none,stroke:#000,stroke-width:1px
    style FT fill:none,stroke:#000,stroke-width:1px
    style FB fill:none,stroke:#000,stroke-width:1px
