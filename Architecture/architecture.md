```mermaid
flowchart TB
    ADMIN["Administrator PC"]

    subgraph AZURE["Microsoft Azure - Australia Southeast"]
        direction TB

        RG["Resource Group<br/>ExampleCo-Cloud-RG"]

        VNET["Virtual Network<br/>ExampleCo-VNet<br/>10.20.0.0/24"]
        SUBNET["Subnet<br/>ExampleCo-Servers-Subnet<br/>10.20.0.0/27"]

        NSG["Network Security Group<br/>ExampleCo-NSG<br/>Allow RDP TCP 3389<br/>Authorised source IP"]

        NIC["Primary Network Interface"]
        VM["ExampleCo-Server01<br/>Windows Server 2025<br/>Standard D2s_v5"]

        PIP["Public IP<br/>Standard, Static"]

        STORAGE["Storage Account<br/>examplecostorage01"]
        CONTAINER["Private Blob Container<br/>company-files"]

        COST["Azure Cost Management<br/>A$50 Monthly Budget"]

        RG -->|"Contains"| VNET
        VNET --> SUBNET
        SUBNET -->|"NIC assigned to subnet"| NIC
        NIC -->|"Attached to"| VM

        RG -->|"Contains"| NSG
        NSG -.->|"Associated with subnet"| SUBNET

        RG -->|"Contains"| PIP
        PIP -.->|"Assigned to NIC IP configuration"| NIC

        RG -->|"Contains"| STORAGE
        STORAGE --> CONTAINER

        COST -.->|"Cost analysis reviewed for this resource group"| RG
    end

    ADMIN -->|"RDP - TCP 3389"| PIP
    ADMIN -.->|"Entra ID authenticated access"| CONTAINER
```
