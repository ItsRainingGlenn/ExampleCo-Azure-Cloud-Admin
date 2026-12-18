```mermaid
graph TD
    A["Administrator PC"]
    B["Azure Public IP - Standard Static"]
    C["Network Interface"]
    D["ExampleCo Server01 - Windows Server 2025"]
    E["ExampleCo Virtual Network - 10.20.0.0/24"]
    F["ExampleCo Servers Subnet - 10.20.0.0/27"]
    G["ExampleCo Network Security Group"]
    H["Azure Storage Account"]
    I["Private Container - company-files"]
    J["Azure Cost Management - A$50 Budget"]

    A -->|"RDP - TCP 3389"| B
    B --> C
    C --> D
    E --> F
    G -.->|"Associated with subnet"| F
    H --> I
    A -->|"Authenticated access"| I
    J -.->|"Monitors resource group"| D