# ExampleCo – Azure Cloud Administration Portfolio Project

## Project Overview

This was my first self-directed Azure portfolio project, created to gain practical experience deploying, configuring, securing and managing cloud infrastructure.

I used a fictional company, ExampleCo, as the basis for the project and built a small cloud environment using Microsoft Azure.

The focus was on understanding how different Azure services work together, making cost-conscious configuration decisions, testing security controls and documenting practical results.

## Project Objectives

- Deploy and configure a Windows Server virtual machine.
- Build a virtual network and configure network security.
- Set up secure cloud storage.
- Manage permissions using Azure RBAC.
- Test data protection and recovery.
- Monitor cloud expenditure and identify cost-saving opportunities.
- Document infrastructure and testing results.

## Technologies and Tools

- Microsoft Azure
- Windows Server 2025 Datacenter
- Azure Virtual Machines
- Azure Virtual Network (VNet)
- Network Security Groups (NSG)
- Azure Blob Storage
- Microsoft Entra ID
- Role-Based Access Control (RBAC)
- Azure Cost Management
- Azure Advisor
- Diagrams.net (draw.io)
- Markdown documentation
- CSV test data

## Infrastructure Configuration

The environment was deployed in the Australia Southeast Azure region.

### Architecture Diagram

The following diagram illustrates the main components of the Azure environment and how they are connected.

![ExampleCo Azure Architecture](Architecture/architecture.png)

### Infrastructure Details

| Component | Configuration |
|---|---|
| Resource Group | ExampleCo-Cloud-RG |
| Virtual Network | ExampleCo-VNet |
| Address Space | 10.20.0.0/24 |
| Server Subnet | ExampleCo-Servers-Subnet |
| Subnet Range | 10.20.0.0/27 |
| Network Security Group | ExampleCo-NSG |
| Virtual Machine | ExampleCo-Server01 |
| Operating System | Windows Server 2025 Datacenter |
| VM Size | Standard D2s_v5 |
| OS Disk | 127 GiB Standard SSD LRS |
| Public IP | Standard, Static |

### Network Security

Created a Network Security Group and associated it with the server subnet.

Configured an inbound rule allowing Remote Desktop Protocol (RDP) access over TCP port 3389, restricted to my authorised home public IP address.

Successfully connected to the Windows Server virtual machine using Remote Desktop.

Configured scheduled VM shutdown to reduce unnecessary compute expenditure.

## Cloud Storage and Security

Created an Azure Storage Account named `examplecostorage01` using Standard performance and locally redundant storage (LRS).

Created a private Blob Storage container named `company-files`.

Configured the storage account with:

- Anonymous blob access disabled.
- Storage account key access disabled.
- Microsoft Entra ID authentication.
- Secure transfer required.
- Minimum TLS version 1.2.
- Network access restricted to selected IP addresses.
- Microsoft-managed encryption keys.

Uploaded a sample company IT asset register in CSV format.

### Storage Access Testing

Tested access to the uploaded file using two different methods:

1. Authenticated access through Azure was successful, allowing the file to be downloaded.
2. Access through an unauthenticated private browser session was denied.

This confirmed that the file was not publicly accessible without authentication.

## Identity and Access Management

Reviewed Azure Role-Based Access Control (RBAC).

Verified the existing Owner role inherited at subscription level and the Storage Blob Data Contributor role assigned at the Storage Account scope.

This demonstrated the difference between managing Azure resources and accessing the data stored within them.

The exercise also introduced the principle of least privilege, where users should receive only the permissions required for their tasks.

## Data Protection and Recovery

Configured Azure Blob Soft Delete and Container Soft Delete with a seven-day retention period.

Performed a recovery test by:

1. Uploading a sample company asset register.
2. Deleting the file.
3. Viewing the deleted blob.
4. Successfully restoring the file using the undelete function.

This demonstrated how Azure Blob Storage can help recover accidentally deleted data.

## Cost Management and Optimisation

Created a monthly A$50 Azure budget with notification thresholds at 50%, 80% and 100%.

Reviewed Azure Cost Management to monitor resource expenditure and Azure Advisor to check for optimisation recommendations.

### Cost-Conscious Resource Selection

Cost was considered during the initial deployment to avoid unnecessary expenditure.

- Selected a Standard D2s_v5 virtual machine rather than a larger, more expensive VM.
- Used a 127 GiB Standard SSD LRS OS disk rather than Premium SSD storage.
- Selected locally redundant storage (LRS) for the storage account.
- Avoided deploying additional resources that were not required for the project.
- Configured scheduled shutdown to reduce unnecessary VM running time.

### VM Cost Comparison

Compared continuous virtual machine operation against an eight-hour weekday operating schedule.

Based on the quoted VM compute rate of US$0.217 per hour:

| Operating Schedule | Estimated Monthly Compute Cost |
|---|---:|
| Running 24 hours a day, 7 days a week | US$158.41 |
| Running 8 hours a day, 5 days a week | US$37.61 |

This represents a potential compute cost reduction of approximately 76%.

The exercise demonstrated that deallocating a virtual machine stops compute charges, while supporting resources such as managed disks and public IP addresses can continue to incur costs.

### Actual Cost Review

Reviewed Azure Cost Analysis for the project resource group.

No actual cost data was reported at the time of review. Therefore, the cost comparison uses estimated compute pricing rather than actual billed expenditure.

Additional cost calculations and supporting evidence are available in the [Cost-Analysis folder](Cost-Analysis/Cost-comparison.md).

## Testing Results

The following activities were completed successfully:

- Windows Server 2025 deployed and accessed through RDP.
- Virtual network and subnet configured.
- Network Security Group configured and associated.
- Remote access restricted to an authorised IP address.
- Private Blob Storage container created.
- Authenticated file download tested successfully.
- Unauthenticated file access denied.
- RBAC permissions reviewed and verified.
- Deleted file successfully recovered using Blob Soft Delete.
- VM deallocation tested.
- Azure budget and cost optimisation reviewed.

## Project Outcome

This project provided practical experience with Azure cloud administration, networking, virtual machines, storage, security, access management and cost optimisation.

It also provided an opportunity to practise technical documentation, architecture diagramming and recording practical test results.

The environment was created as a learning and portfolio project rather than a production deployment. Configuration choices and test results were documented to demonstrate an understanding of the services and their purpose.

## Project Evidence

The following screenshots demonstrate selected configuration and testing activities completed during the project.

### Virtual Machine Deployment

![Windows Server Desktop](Screenshots/06-Windows-Server-Desktop.png)

### Storage Security Testing

![Unauthorised Access Denied](Screenshots/12-Unauthorised-Access-Denied.png)

### Data Recovery

![Successful File Recovery](Screenshots/22-File-Recovery-Success.png)

### Cost Management

![Azure Monthly Budget](Screenshots/14-monthly-budget-alert.png)

### Azure Resource Dependencies

Azure Resource Visualizer was used to inspect the deployed resources and their relationships.

![Azure Resource Visualizer](Screenshots/24-Azure-Resource-Visualizer.png)

Additional screenshots and supporting evidence are available in the Screenshots folder.
