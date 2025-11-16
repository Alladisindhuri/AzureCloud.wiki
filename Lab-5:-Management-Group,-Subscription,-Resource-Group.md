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

## Steps to see Subscriptions

1. Sign in to Azure Portal Open: https://portal.azure.com/


<img width="1896" height="958" alt="image" src="https://github.com/user-attachments/assets/fa51cb8f-4363-45a9-918b-f4ae60c2f30f" />


2. In the left menu (or search bar)/ click on All Services
<img width="1911" height="864" alt="image" src="https://github.com/user-attachments/assets/37e76cb0-d399-4a5d-a103-4cd6a0102cd2" />


3. Type “Subscriptions”.

<img width="1866" height="956" alt="image" src="https://github.com/user-attachments/assets/b9e3c03b-d467-4b93-a0d3-04af37117e89" />


4. Click Subscriptions from the results.

<img width="1909" height="851" alt="image" src="https://github.com/user-attachments/assets/6b708a36-8b51-4382-9fd7-4da927944e04" />


5. You can now view:
* All subscriptions you have access to
* Subscription IDs

<img width="1908" height="851" alt="image" src="https://github.com/user-attachments/assets/6bfa0061-c982-4955-bae9-660af195526d" />

# Resource Group

An Azure resource group is a container for organizing related Azure resources like virtual machines, storage accounts, and virtual networks. These resources share the same lifecycle, allowing them to be deployed, updated, or deleted together as a single unit.

## Steps to create Resource Group:

1. Open Management group

<img width="1899" height="874" alt="image" src="https://github.com/user-attachments/assets/a3cf418f-8541-44df-b791-7473d48043ab" />

2. Click on the Subscription you want to create a "Resource group".

<img width="1876" height="842" alt="image" src="https://github.com/user-attachments/assets/ad0197e0-8477-4c81-8de1-19fa0121a1d4" />

3. Now click on "Resource Group".

<img width="1876" height="842" alt="image" src="https://github.com/user-attachments/assets/2fd416df-7334-4fd3-b86c-f45f6f0c718e" />

<img width="1908" height="873" alt="image" src="https://github.com/user-attachments/assets/959ffce8-e40b-4eea-b561-6a5896548674" />

4. Click on Create, You'll see a + Create or Create resource group button at the top.

<img width="1907" height="872" alt="image" src="https://github.com/user-attachments/assets/465de313-1579-4cf0-b66c-51b59d8bc136" />

<img width="1910" height="777" alt="image" src="https://github.com/user-attachments/assets/bb8c88a0-e334-4150-9955-e424f23f402f" />

5. Provide the Resource Group Name and Now click on "review and create" button.

<img width="1915" height="877" alt="image" src="https://github.com/user-attachments/assets/5a42d9b4-7354-43c5-b725-880ea6f0025c" />

6. Now click on "Create" button.

<img width="1917" height="871" alt="image" src="https://github.com/user-attachments/assets/0a4a8aa8-a849-4550-ab05-32a7361415d6" />

<img width="1912" height="872" alt="image" src="https://github.com/user-attachments/assets/56be87ae-ca5d-4768-b3bb-5372cd78ed51" />

7. Refresh and you can see the resource group in the page.

<img width="1918" height="867" alt="image" src="https://github.com/user-attachments/assets/b82fb6ec-560c-408d-8a09-1af45521f587" />


8. we have created two resource groups Flipkart_compute and Flipkart_network.

<img width="1906" height="857" alt="image" src="https://github.com/user-attachments/assets/d1c5c32d-13aa-4794-9d8c-f2da50941a06" />

<img width="1892" height="877" alt="image" src="https://github.com/user-attachments/assets/0b59ee4f-325b-42a1-9b99-253201acf9f5" />

