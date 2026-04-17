# Nat Gateway
Objective:

### Steps to Login to Private Server:

* Login to Bastion server. Then SSH into the Flip Server.
* Since in azure for oracle linux i hav ecreated username and password. Enter below command
ssh username@<private-ip>
eg:
```
ssh azureuser@172.17.0.4
```
Then enter password when prompted.

<img width="800" height="517" alt="image" src="https://github.com/user-attachments/assets/eb3802a6-ed8a-452b-8a46-3f8355be2349" />

* Now we logged into flip-Server.
* Now if I try to import/download and packages or softwares from internet to the flip-server.

<img width="1092" height="352" alt="image" src="https://github.com/user-attachments/assets/fa286c97-e206-417e-aa45-b495bfecd1a6" />

* It is not downloading/importing. 

## Steps to Create Nat Gateway
1. Click on All Services. Click on Networking. Click on Nat Gateway.

<img width="1919" height="874" alt="image" src="https://github.com/user-attachments/assets/9976816b-d391-4d79-ad53-80fa7d390482" />

<img width="1919" height="869" alt="image" src="https://github.com/user-attachments/assets/2b42c58b-3ef8-4866-8671-432e21af799f" />

2. Click on create. Select Subscription(for spoke we select spoke subscription), resource group, Enter Nat gateway Name.

<img width="1911" height="864" alt="image" src="https://github.com/user-attachments/assets/60a69a15-7cc6-43f0-aba0-d263d735f30d" />

3. Click on Outbound IP.

<img width="1475" height="818" alt="image" src="https://github.com/user-attachments/assets/65398e5b-c4f8-422b-9a61-711e3ddac15d" />

4. Click on Add public IP addressess button. 
<img width="1904" height="870" alt="image" src="https://github.com/user-attachments/assets/890cd798-d1ce-463f-b028-08b9c23a447e" />

5. Select Public IP address. Click on Save.

<img width="1915" height="840" alt="image" src="https://github.com/user-attachments/assets/ee938c71-978d-4233-ae6c-8d3fe2ff0a2b" />

<img width="920" height="703" alt="image" src="https://github.com/user-attachments/assets/97750aae-b531-46a3-b2af-0cd3484365e0" />

6. Click on Networking. Select Virtual Network. Select Subnet. Select tags.

<img width="1522" height="874" alt="image" src="https://github.com/user-attachments/assets/2c61a90f-5983-4854-9e76-659b19480975" />

 7. Click on Review and Create. Click on Create.

<img width="1367" height="826" alt="image" src="https://github.com/user-attachments/assets/18d79bb8-442f-49cc-a83f-1189e874a75b" />
<img width="1163" height="739" alt="image" src="https://github.com/user-attachments/assets/d6f4f088-10af-4b5b-9b0d-40617ae85a73" />
<img width="1910" height="882" alt="image" src="https://github.com/user-attachments/assets/ff9c17e4-9d2f-4707-ab14-db52190e8cca" />

8. Go to Virtual Networks. Open Flip_Vnet. Click on settings. Click on Subnets. Click on Flip_Subnet. In Security, In NAT Gateway, we can see Flip-NatGateway.
