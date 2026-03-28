```mermaid
flowchart TD
    %% Frontend Entry
    subgraph FRONTEND_TOP ["Frontend"]
        A["Upload Document"]
    end

    %% Backend Boundary
    subgraph BACKEND ["Backend System"]
        B["File Validation & OCR"] --> C
        
        subgraph AI_PROCESSING ["AI & Memory Layer"]
            C["Vector Store"] <--> D[["Harvey AI API"]]
        end
        
        D --> E
        
        subgraph ANALYSIS ["Logic Engine"]
            F["Market Data API"] --> E["Rule Engine"]
        end
        
        E --> G["Result Formatter"]
    end

    %% Frontend Exit
    subgraph FRONTEND_BOTTOM ["Frontend"]
        H["Results Dashboard"]
    end

    %% Cross-Boundary Connections
    A --> B
    G --> H

    %% Classic Styling (Black & White)
    style BACKEND fill:none,stroke:#000,stroke-width:2px,stroke-dasharray: 5 5
    style AI_PROCESSING fill:none,stroke:#333,stroke-width:1px
    style ANALYSIS fill:none,stroke:#333,stroke-width:1px
    style FRONTEND_TOP fill:none,stroke:#000,stroke-width:1px
    style FRONTEND_BOTTOM fill:none,stroke:#000,stroke-width:1px
