# Creation of Network Security Group and attaching it to subnet 

## Network Security Group: An Azure Network Security Group (NSG) is a security feature that filters network traffic to and from Azure resources in an Azure virtual network by using security rules. NSGs can be associated with a subnet or a virtual machine's network interface, and they use rules to allow or deny inbound and outbound traffic based on criteria like IP address, port, and protocol.


## Steps to Create Network Security Group in Azure

1. Log in to Azure.
2. Click on Navigational Menu/burger Menu
3. Click on All Services
4. Click on Networking.
5. In Network Security Section, click on "Network Security Groups".

<img width="1900" height="968" alt="image" src="https://github.com/user-attachments/assets/82d43f35-e843-48bf-a4e9-ede7b77c303d" />

<img width="1905" height="877" alt="image" src="https://github.com/user-attachments/assets/c96804e7-ebd4-44ca-aed0-2e1c863e6ddf" />


6. Click on Create. Create Securitu Group page will open.

<img width="1903" height="876" alt="image" src="https://github.com/user-attachments/assets/8f740e2b-0014-4bdf-8943-eb1781a0f005" />

7. Select the Resource Group and give name.

<img width="1878" height="865" alt="image" src="https://github.com/user-attachments/assets/41e1baa0-f42c-4bf9-97bd-639aa801dea2" />

8. Click on Review and Create. Then review the details and click on Create.

<img width="1860" height="870" alt="image" src="https://github.com/user-attachments/assets/080e0edc-4348-46b4-bf72-c1b8d3dc9734" />

<img width="1893" height="867" alt="image" src="https://github.com/user-attachments/assets/1d21d5fc-1d7f-4e37-b697-3a946483c03c" />

<img width="1898" height="863" alt="image" src="https://github.com/user-attachments/assets/af98fc8d-56a1-493b-859c-b007dda25422" />

## Steps to attach Network Security Group(NSG) to Subnet

1. Log in to Azure.
2. Click on Navigational Menu/burger Menu
3. Click on All Services
4. Click on Networking.
5. In Network Foundation Section, click on Virtual Networks.

<img width="1905" height="863" alt="image" src="https://github.com/user-attachments/assets/458ab756-abfc-45db-8547-a9e636cfeb6c" />

6. Click on Hub_Vnet. Click on Subnets

<img width="1908" height="858" alt="image" src="https://github.com/user-attachments/assets/32d7cd2c-eb58-48bc-8a39-bfb8fca5b7d5" />

7. Click on any subnet. click on Network security Group dropdown and select the NSG. Now click on Save.

<img width="1919" height="861" alt="image" src="https://github.com/user-attachments/assets/5a3c164a-835a-4ac5-9e8b-05ef62ed9ec2" />

<img width="1913" height="975" alt="image" src="https://github.com/user-attachments/assets/e21b76be-f408-49e4-85b2-2824621337e7" />

8. Repeat same for other Subnets.

<img width="1908" height="962" alt="image" src="https://github.com/user-attachments/assets/0cc44dce-78c8-4789-8d55-eb2fb568a3b4" />

<img width="1892" height="887" alt="image" src="https://github.com/user-attachments/assets/f8a5f192-dc6c-484e-b193-6bf97a6cf2b3" />

<img width="1900" height="863" alt="image" src="https://github.com/user-attachments/assets/5a5785d9-d859-403e-9b3b-8da6a29121bf" />



