### Management group
Azure management groups are containers that help you organize and govern subscriptions and resources by creating a hierarchy. You can apply policies, access controls, and compliance rules at the management group level, and they are automatically inherited by all subscriptions and resources within that group. This allows for easier, large-scale management and governance of your Azure environment. 

## Key features
### Hierarchy
You can create a hierarchy of management groups to mirror your organization's structure, with a maximum of six levels deep.
### Inheritance
Governance conditions like policies and access controls applied to a management group are inherited by all subscriptions and resources underneath it.
Bulk management: Management groups allow you to manage multiple subscriptions at once, saving time and reducing errors.
[Azure Role-Based Access Control (RBAC)](https://www.google.com/search?q=Azure+Role-Based+Access+Control+%28RBAC%29&rlz=1C1VDKB_enIN932IN932&oq=management+group&gs_lcrp=EgZjaHJvbWUqBwgBEAAYgAQyCQgAEEUYORiABDIHCAEQABiABDIHCAIQABiABDIHCAMQABiABDIHCAQQABiABDIHCAUQABiABDIHCAYQABiABDIGCAcQRRg80gEJMTI2MjNqMGo3qAIAsAIA&sourceid=chrome&ie=UTF-8&ved=2ahUKEwjSksj9zPSQAxUsbvUHHY_7Bv0QgK4QegYIAQgAEA4): You can assign Azure roles to management groups, and those roles are inherited down the hierarchy to all child resources.
Policy enforcement: You can apply Azure Policies to management groups to enforce rules across all nested subscriptions and resources.
Single point of control: Instead of applying policies or role assignments to individual subscriptions, you can apply them to a single management group for a centralized point of management. 
How to use them
Create a hierarchy: Structure your management groups to match your organizational needs, such as by department, project, or environment.
Assign roles: Use RBAC to grant permissions at the management group level to provide access to multiple subscriptions at once.
Apply policies: Implement compliance rules, security settings, and tagging policies on management groups to ensure consistency across your environment.
Move subscriptions: You can move existing subscriptions into different management groups to apply new governance controls or re-organize your environment