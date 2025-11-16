# Azure Management group
Azure management groups are containers that help you organize and govern subscriptions and resources by creating a hierarchy. You can apply policies, access controls, and compliance rules at the management group level, and they are automatically inherited by all subscriptions and resources within that group. This allows for easier, large-scale management and governance of your Azure environment. 

## Key features
### Hierarchy
You can create a hierarchy of management groups to mirror your organization's structure, with a maximum of six levels deep.
### Inheritance
Governance conditions like policies and access controls applied to a management group are inherited by all subscriptions and resources underneath it.
### Bulk management
Management groups allow you to manage multiple subscriptions at once, saving time and reducing errors.
### Azure Role-Based Access Control (RBAC)
You can assign Azure roles to management groups, and those roles are inherited down the hierarchy to all child resources.
### Policy enforcement
You can apply Azure Policies to management groups to enforce rules across all nested subscriptions and resources.
### Single point of control
Instead of applying policies or role assignments to individual subscriptions, you can apply them to a single management group for a centralized point of management. 
## How to use them
### Create a hierarchy
Structure your management groups to match your organizational needs, such as by department, project, or environment.
### Assign roles
Use RBAC to grant permissions at the management group level to provide access to multiple subscriptions at once.
### Apply policies
Implement compliance rules, security settings, and tagging policies on management groups to ensure consistency across your environment.
### Move subscriptions
You can move existing subscriptions into different management groups to apply new governance controls or re-organize your environment

# Azure Subscriptions
An Azure subscription is a logical container for Azure services and provides a single billing unit for all resources deployed within it, including virtual machines, databases, storage accounts, and more. Each subscription is linked to an Azure account and serves as an administrative boundary for managing cloud resources.

Subscriptions enable administrators to control access and delegate responsibilities using Role-Based Access Control (RBAC). Organizations often create multiple subscriptions to separate billing, isolate environments (such as development, testing, and production), or define clear divisions of responsibility across teams and departments.

## Key Aspects of an Azure Subscription

### Logical grouping
An Azure subscription provides a logical container for provisioning and managing related resources such as virtual machines, databases, storage accounts, and virtual networks.

### Billing unit
Each subscription functions as an independent billing unit, generating its own invoices, cost reports, and usage data.

### Administrative boundary
The subscription owner acts as a global administrator for that subscription and can delegate access using Role-Based Access Control (RBAC).

### Resource organization
Multiple subscriptions can be used to organize resources by project, department, customer, or environment (e.g., production, development, testing), helping separate costs, responsibilities, and governance requirements.

### Connection to identity services
Every subscription is associated with a specific Microsoft Entra ID (formerly Azure Active Directory) tenant, which manages users, groups, and permissions linked to the subscription.

### Limits and quotas
Subscriptions include resource limits and quotas—for example, the number of vCPUs available in a region. These quotas can be increased by submitting requests through Azure support.

## Steps to See Management Group 
1. Sign in to Azure Portal Open: https://portal.azure.com/


<img width="1896" height="958" alt="image" src="https://github.com/user-attachments/assets/fa51cb8f-4363-45a9-918b-f4ae60c2f30f" />


2. In the left menu (or search bar)/ click on All Services, search for “Management groups”.

<img width="1901" height="907" alt="image" src="https://github.com/user-attachments/assets/31b8e4b5-d7af-4576-ad71-eed1baeadd1d" />


3. Click Management groups.

<img width="1919" height="961" alt="image" src="https://github.com/user-attachments/assets/8c9bef5c-0f10-4739-9a21-b148f0cb9d3c" />


4. You will now see all management groups you have access to

* The hierarchy (root management group, child groups, etc.)

* The subscriptions attached to each management group

<img width="1917" height="995" alt="image" src="https://github.com/user-attachments/assets/f3516abb-2df3-4044-bad6-6c56ffd2e2f7" />

## Steps to see Subscriptions in Azure Portal

1. In the Azure Portal search bar, type “Subscriptions”.

2. Click Subscriptions from the results.

3. You can now view:
* All subscriptions you have access to
* Subscription IDs

## Azure Subscriptions
An Azure subscription is a logical container that groups related Azure resources, like virtual machines and databases, for billing and management purposes. It acts as a billing boundary, determining how services are charged, and as an access control boundary, allowing you to delegate permissions to manage the resources within it. 
## Key functions of an Azure subscription
### Billing boundary
All resources within a subscription are grouped and billed together, with costs tracked against the subscription. 
### Access control
Subscriptions define who has permission to access and manage the resources they contain. 
### Resource grouping
It holds a group of related technical or business resources, such as virtual machines, storage, and databases. 
### Authentication
Each subscription is linked to a single Microsoft Entra tenant, which is used for authentication and authorization. 

# Resource Group

An Azure resource group is a container for organizing related Azure resources like virtual machines, storage accounts, and virtual networks. These resources share the same lifecycle, allowing them to be deployed, updated, or deleted together as a single unit.

