# Route in Azure
In Azure, route tables define how traffic flows out of a subnet in a Virtual Network (VNet). They contain routes (destination IP ranges + next hop types) that override or extend Azure’s default system routes, allowing you to control traffic to the internet, on-premises, or through appliances like firewalls.
<!-- 
🔍 Key Concepts
- System Routes: Automatically created by Azure for intra-VNet traffic, internet access, and peering.
- User-Defined Routes (UDRs): Custom rules you add to override defaults.
- Association: Each subnet can be linked to one route table.
- Next Hop Types:
- Internet
- Virtual Network Gateway (VPN/ExpressRoute)
- Virtual Appliance (firewall/NVA)
- None (drop traffic)

🛠️ Common Configurations
- Public Subnet (Web Servers):
- Route: 0.0.0.0/0 → Internet
- Requires Public IP + NSG inbound rules.
- Private Subnet (App Servers):
- Route: 0.0.0.0/0 → NAT Gateway
- Outbound-only internet connectivity.
- Secure Subnet (Databases):
- Route: 0.0.0.0/0 → Azure Firewall
- Ensures traffic inspection and logging.
- Hybrid Connectivity:
- Route: 10.10.0.0/16 → Virtual Network Gateway
- Connects to on-premises via VPN or ExpressRoute.
-->

## Steps

1. Click on All Services, Networking, virtual Netwoks

<img width="1862" height="884" alt="image" src="https://github.com/user-attachments/assets/a57d95af-f8ae-4efc-8417-3c181fbee535" />


2. Click on Route Tables

<img width="1914" height="864" alt="image" src="https://github.com/user-attachments/assets/e531fa0d-8d48-40e8-b541-cc0f6d92f61a" />

3. Click on "Create".Select "Resource Group", Provide Route table Name

<img width="1911" height="864" alt="image" src="https://github.com/user-attachments/assets/af1b60ed-187c-413b-9fb4-4ea430155522" />

<img width="1918" height="857" alt="image" src="https://github.com/user-attachments/assets/a8513c15-7e88-48dc-8dfb-ba45b80fd595" />

<img width="1907" height="866" alt="image" src="https://github.com/user-attachments/assets/09103f9a-0352-4828-b87b-041ae93e8121" />

4. Click on Review and Create. Revoew all the details. Now click on Create.

<img width="1878" height="810" alt="image" src="https://github.com/user-attachments/assets/29d0f74b-0efe-4a05-996a-8f0196874933" />

<img width="1878" height="810" alt="image" src="https://github.com/user-attachments/assets/e6daa862-073a-4e72-af17-8f62bb4f98c0" />

<img width="1908" height="867" alt="image" src="https://github.com/user-attachments/assets/955ad683-2da5-434d-b04a-13dc0f60ff10" />


5. Click on the Route Table. click on Setting, Routes.

<img width="1915" height="896" alt="image" src="https://github.com/user-attachments/assets/93a69198-655e-49e2-87b6-e37a70aeed06" />

6. Click on Add. Provide name, Destination Type(Ip address), Destination address/CIDR address, Next Hop type(internet). Click on Add. 

<img width="1911" height="885" alt="image" src="https://github.com/user-attachments/assets/03a1a239-bac3-49a3-b07d-77eec854208b" />

<img width="1910" height="870" alt="image" src="https://github.com/user-attachments/assets/116b65a9-2aa2-4d25-9422-a6520488d02a" />

<img width="1897" height="897" alt="image" src="https://github.com/user-attachments/assets/1448266b-5a7d-440a-ae69-b94fe2500b24" />


## Attach Route table to Subnet

1. Click on All Services, Networking, virtual Netwoks

<img width="1862" height="884" alt="image" src="https://github.com/user-attachments/assets/a57d95af-f8ae-4efc-8417-3c181fbee535" />

2. Click on Hub_Vnet, Settings, Subnet.


<img width="1908" height="878" alt="image" src="https://github.com/user-attachments/assets/1a6ce048-9932-4395-9d51-f5a74648940c" />

3. Click on Public Subnet, Select route table. Click on Save.

<img width="1904" height="918" alt="image" src="https://github.com/user-attachments/assets/6dd12114-7b2d-4639-a2d6-a7db7c8590a9" />

<img width="1910" height="873" alt="image" src="https://github.com/user-attachments/assets/5cfda2e0-7f60-44cc-a9c9-f269ffdc8c03" />

<img width="1889" height="862" alt="image" src="https://github.com/user-attachments/assets/60788c98-2457-488b-95d7-bd9d67a1a22d" />

 