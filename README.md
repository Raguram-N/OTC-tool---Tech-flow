````mermaid
flowchart LR
    %% Frontend Entry
    subgraph UI_IN ["Frontend"]
        A["Upload<br/>Document"]
    end

    %% Backend Boundary
    subgraph BACKEND ["Backend System"]
        direction LR
        
        B["Text extraction & <br/> clean up"] ==>  c["Secured inputs + <br/> customized prompts"] ==> AI
        
        subgraph AI [" AI & Memory Layer "]
            direction TB
            C[("Vector Store")] <--> D[["Harvey AI"]]
        end
        
        AI ==> AN
        
        subgraph AN [" Logic Engine "]
            direction TB
            F["External Market Data"] <--> E["Internal Rule Engine"]
        end
        
        AN ==> G["output<br/>Clean up & Format"]
    end

    %% Frontend Exit
    subgraph UI_OUT ["Frontend"]
        H["Results<br/>Dashboard"]
    end

    %% Main Connections
    A ==> B
    G ==> H

    %% Classic Styling
    style BACKEND fill:none,stroke:#000,stroke-width:2px,stroke-dasharray: 5 5
    style AI fill:none,stroke:#666,stroke-width:1px
    style AN fill:none,stroke:#666,stroke-width:1px
    style UI_IN fill:none,stroke:#000,stroke-width:1px
    style UI_OUT fill:none,stroke:#000,stroke-width:1px
