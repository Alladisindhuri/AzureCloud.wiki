# Adding rules in Network Security Group in Azure

## Network Security Group Rules
* **Security Rules:** NSGs contain rules that define what traffic is allowed or denied. Each rule has a priority, and the first matching rule is applied.
* **Inbound vs. Outbound:** You can create both inbound rules (for traffic coming into a resource) and outbound rules (for traffic going out).
* **Association:** An NSG can be associated with a virtual machine's network interface, or with an entire subnet.
* **Filtering:** Rules filter traffic based on a combination of source/destination IP address, port, and protocol.
* **Default Rules:** Azure provides default rules that apply when an NSG is created. 
* In Azure, NSG allows all the traffic in that particular Vnet(eg: hub_Vnet(172.16.0.0/16: all the traffic in this range can communicate with each other in this range)
* If there is a conflicting rule, the rule which has higher priority will execute first.

### Key use cases
* **Network Isolation:** NSGs are used to control traffic flow between virtual networks, subnets, and resources.
* **Security:** They act as a basic firewall for your Azure resources, protecting them from unauthorized access.
* **Compliance:** You can configure NSGs to meet specific organizational security policies for network access

## Steps to add Rules in NSG
1. Inbound
2. Outbound

### Steps to add Inbound Rules

1. Log in to Azure.
2. Click on Navigational Menu/burger Menu
3. Click on All Services
4. Click on Networking.
5. In Network Security Section, click on "Network Security Groups".

<img width="1900" height="968" alt="image" src="https://github.com/user-attachments/assets/cd2cb4bd-9c7b-4e3b-ae65-6091c0ecd549" />

6. Click on NSG( where we need to create rules)

<img width="1900" height="865" alt="image" src="https://github.com/user-attachments/assets/9cd460d1-32cf-496c-a25d-c6ca4dfce264" />

<img width="1868" height="871" alt="image" src="https://github.com/user-attachments/assets/e3569e25-8701-4517-ad5a-6af9da5ee5a9" />

7. Click on Settings. Now click on Inbound Security rules.

<img width="1915" height="867" alt="image" src="https://github.com/user-attachments/assets/99333343-9fef-43d7-a0c2-0d68627c1ba7" />

8. Click on Add button. Give the required details like Source, Destination port,protocol, Actions(Allow: if we want to allow that range or select "Deny" if we dont want to allow that range. Click on ADD.

<img width="1912" height="862" alt="image" src="https://github.com/user-attachments/assets/bd98e8b4-49f9-4123-bbc2-9a82d5f80c28" />

<img width="1908" height="851" alt="image" src="https://github.com/user-attachments/assets/87ed8a4e-9572-459f-b0d8-28d8779fe3b1" />

<img width="1914" height="819" alt="image" src="https://github.com/user-attachments/assets/f82670e9-ac99-457c-96a3-58a051f3953a" />

### Steps to add Outbound Rules

1. Log in to Azure.
2. Click on Navigational Menu/burger Menu
3. Click on All Services
4. Click on Networking.
5. In Network Security Section, click on "Network Security Groups".

<img width="1900" height="968" alt="image" src="https://github.com/user-attachments/assets/cd2cb4bd-9c7b-4e3b-ae65-6091c0ecd549" />

6. Click on NSG( where we need to create rules)

<img width="1900" height="865" alt="image" src="https://github.com/user-attachments/assets/9cd460d1-32cf-496c-a25d-c6ca4dfce264" />

<img width="1868" height="871" alt="image" src="https://github.com/user-attachments/assets/e3569e25-8701-4517-ad5a-6af9da5ee5a9" />

7. Click on Settings. Now click on Outbound Security rules.

<img width="1902" height="859" alt="image" src="https://github.com/user-attachments/assets/8c66510a-99f1-4a0c-b16e-1fffa59e73d3" />

8. Click on Add. Give details, Source all(*), Destination port(*), Protocol "Any", Action "Allow"(if we want to allow that range or select "Deny" if we dont want to allow that range), priority.

<img width="1906" height="851" alt="image" src="https://github.com/user-attachments/assets/282d8b86-5792-4462-bc80-d064747034f9" />

<img width="1913" height="871" alt="image" src="https://github.com/user-attachments/assets/af97243b-9be5-42bb-92a2-1cbbeda918f1" />

9.click on Add.

<img width="1896" height="858" alt="image" src="https://github.com/user-attachments/assets/ca69a31b-0e04-48a9-9c97-119d54eb8a39" />


