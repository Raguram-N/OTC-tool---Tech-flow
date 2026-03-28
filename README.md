```mermaid
flowchart TD
    A["Frontend:<br>Upload Document"] --> B["Backend:<br>File Handling"]
    B --> C["Text Extraction<br>& Cleaning"]
    C --> D["Secured inputs + prompts"]
    D --> E["AI Layer:<br>Send to Harvey AI API"]
    E --> F["AI Output:<br>Clause Extraction"]
    F --> G["Data Normalization<br>Layer"]

    %% The Separate Box
    H["Market Data Layer:<br>Fetch Live Rates"] 

    %% Rule Engine Integration
    G --> I["Rule Engine:<br>Apply Policy Validation"]
    H --> I

    I --> J["Final Output<br>Formatter"]
    J --> K["Frontend:<br>Display Results Table"]

    %% Styling to ensure contrast
    style H fill:#f0f4ff,stroke:#0052cc,stroke-width:2px
    style I fill:#fff4e6,stroke:#fb8c00,stroke-width:2px
