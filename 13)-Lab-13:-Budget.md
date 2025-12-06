# Budget in Azure
In Azure, a budget is a cost management tool that lets you set spending limits at the subscription, resource group, or management group level. Budgets help track actual and forecasted costs, trigger alerts when thresholds are exceeded, and drive accountability across teams. They don’t stop consumption but provide visibility and notifications.

## 🔍 What Budgets Do in Azure
- Scope: Budgets can be applied to subscriptions, resource groups, or management groups.
- Tracking: They monitor both actual costs and forecasted costs.
- Alerts: Notifications are triggered when spending crosses defined thresholds (e.g., 80%, 100%).
- Evaluation: Budgets are checked against usage every 24 hours; cost data is usually available within 8–24 hours.
- Non-Enforcement: Budgets don’t block or stop resources; they only inform stakeholders.

## 🛠️ How to Create a Budget
1. Go to Azure Portal → All Services → Management and Governance → Cost management → Monitoring → click on Budget.

<img width="1850" height="858" alt="image" src="https://github.com/user-attachments/assets/b717b296-15fe-45f8-94b4-8b347131bbc8" />

<img width="1896" height="857" alt="image" src="https://github.com/user-attachments/assets/36f2941c-dd83-4df9-81ae-dfd546341586" />

2. Click on Add. 

<img width="1916" height="871" alt="image" src="https://github.com/user-attachments/assets/96176c37-7733-4f39-a743-3560309af57a" />

3. Enter details like Name,Filter( Subscription name: Azure Subscription1), Budget Amount, Alert condition(Actual Cost), Click on Next.
Set Alert Conditions, Enter Email, Click on create". 

<img width="1911" height="873" alt="image" src="https://github.com/user-attachments/assets/8f8f3246-4daf-49d9-8a20-f37a6cb533ca" />
 
<img width="1568" height="846" alt="image" src="https://github.com/user-attachments/assets/d00bc8c7-de57-4c33-8a54-136ddf2683ab" />

<img width="1893" height="859" alt="image" src="https://github.com/user-attachments/assets/5060406b-6758-4c66-9454-4434e840695d" />


## 📊 Example
Suppose you want to control costs for a project in Resource Group RG-Analytics:
- Create a monthly budget of $50.
- Add alerts at 80% ($40) and 100% ($50).
- Azure will notify the project owner when costs approach or exceed these limits.

## ⚠️ Risks & Best Practices
- Risk: Budgets don’t enforce limits—resources will continue consuming even after thresholds.
- Risk: Delays in cost data (up to 24 hours) mean sudden spikes may not be caught immediately.
- Best Practices:
- Pair budgets with tags (e.g., CostCenter, Environment) for granular tracking.
- Use Azure Policy to enforce tagging and governance.
- Combine budgets with Azure Advisor recommendations for optimization.
- Review Cost Analysis dashboards regularly to adjust budgets.

<!--
🧩 Integration with FinOps
Budgets are part of the FinOps framework in Azure:
- Visibility: Monitor costs across teams.
- Governance: Drive accountability with alerts.
- Forecasting: Compare actual vs. forecasted spend.
- Optimization: Investigate variances and adjust workloads.
-->


In short: Azure budgets are a governance tool for monitoring and alerting on cloud spend. They’re most effective when combined with tagging, cost analysis, and policies to enforce accountability.
