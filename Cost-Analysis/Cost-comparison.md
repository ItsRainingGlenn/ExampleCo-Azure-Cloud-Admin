# ExampleCo – Azure Cost Management and Optimisation

## Objective

Investigate ways to minimise Azure infrastructure costs while maintaining sufficient resources to complete the project requirements.

## Cost-Conscious Resource Selection

Cost was considered during the initial deployment to avoid unnecessary expenditure.

- Selected a Standard D2s_v5 virtual machine rather than a larger, more expensive VM.
- Used a 127 GiB Standard SSD LRS OS disk rather than premium storage.
- Selected locally redundant storage (LRS) for the storage account.
- Avoided deploying additional resources that were not required for the project.
- Configured scheduled shutdown to reduce unnecessary VM running time.

The environment was designed to provide sufficient resources for the exercises while keeping estimated running costs as low as practical.

## VM Cost Comparison

**Virtual Machine:** ExampleCo-Server01  
**Size:** Standard D2s_v5  
**Quoted compute rate:** US$0.217 per hour.

| Operating Schedule | Estimated Monthly Compute Cost |
|---|---:|
| Running 24 hours a day, 7 days a week | US$158.41 |
| Running 8 hours a day, 5 days a week | US$37.61 |

**Estimated monthly saving:** US$120.80 (approximately 76%).

These figures demonstrate the potential savings from limiting VM running time to periods when it is actually required.

## Actions and Findings

- Configured scheduled shutdown to prevent unnecessary running time.
- Manually deallocated the virtual machine when it was not required.
- Confirmed that compute charges stop when the VM is deallocated.
- Identified that supporting resources, including managed disks and public IP addresses, can continue incurring charges.
- Reviewed Azure Cost Management and Azure Advisor for cost monitoring and optimisation opportunities.
- Created a monthly A$50 budget with notification thresholds at 50%, 80% and 100%.

## Actual Cost Review

Reviewed Azure Cost Analysis for the project resource group.

No actual cost data was reported at the time of review. Therefore, the cost comparison above uses the quoted VM compute rate rather than actual billed expenditure.

## Conclusion

This exercise demonstrated that Azure costs can be managed through careful resource selection, appropriate storage tiers, scheduled shutdown and VM deallocation.

A significant reduction in compute expenditure is possible by avoiding unnecessary VM running time. It is also important to monitor supporting resources, as some charges can continue even when a virtual machine is deallocated.

The project highlighted the importance of considering cost throughout the deployment process rather than only reviewing expenditure after resources have been created.

*Note: All cost comparisons are estimates based on the quoted hourly compute rate. They exclude storage, networking, public IP and other potential charges. Actual billing may vary.*