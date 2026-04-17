# Azure Blob Storage
Azure Blob Storage is a cloud-based object storage service provided by Microsoft for storing large amounts of unstructured data such as text, images, videos, backups, and logs.

It is designed for:

Massive scalability
High availability
Secure and cost-effective storage

## Install Azure CLI

1. Login to Flip server and execute the below three commands.
```
sudo rpm --import https://packages.microsoft.com/keys/microsoft.asc
```
```
sudo dnf install -y https://packages.microsoft.com/config/rhel/8/packages-microsoft-prod.rpm
```
```
sudo dnf install -y azure-cli
```
<img width="1911" height="1009" alt="image" src="https://github.com/user-attachments/assets/a14a8789-7ca1-4d78-823d-0744d2eadce9" />
<img width="1879" height="1005" alt="image" src="https://github.com/user-attachments/assets/cc84ae1c-91fc-4ace-8258-4299df8aa9f3" />

## Steps to Create Blob Storage

1. Click on All Services. Click on Storage. Click on Storage Accounts.

<img width="1919" height="838" alt="image" src="https://github.com/user-attachments/assets/707c3873-cbf4-46ac-a87f-03c490094ac7" />
<img width="1472" height="716" alt="image" src="https://github.com/user-attachments/assets/5a92899d-6539-4832-94a9-1d4c672ce49b" />

2. Click on Create. 

3. Select spoke compute and Storage resource group. Enter name, Select Azure Blob storage, standard, LRS.

<img width="1680" height="868" alt="image" src="https://github.com/user-attachments/assets/5a014282-5afb-4ccf-b43c-675f8c1fa728" />
<img width="1013" height="881" alt="image" src="https://github.com/user-attachments/assets/a45769f4-bd04-427c-a052-9c51e2308ddd" />

4. Click on Next. Select Access Tier as Hot(standard), Cool(Infrequent), Cold(Archieve).

<img width="1052" height="879" alt="image" src="https://github.com/user-attachments/assets/62f585ba-5f46-4b22-ab40-b97aad87f2a7" />

5. Click on Private endpoint. Select Subscription, Resource Group, Location. Enter Name, Select Blob as Target Sub resource type, Select Virtual Network, Select Subnet.Select DNS as Yes. 

<img width="1917" height="881" alt="image" src="https://github.com/user-attachments/assets/96249c2d-0154-4ff5-8bff-b36bc4446271" />

<img width="1194" height="863" alt="image" src="https://github.com/user-attachments/assets/432bee12-122b-48e3-a1d9-d887d6eafee5" />

<img width="1216" height="880" alt="image" src="https://github.com/user-attachments/assets/4bb6f88f-7721-4ab3-a35d-313f54046d09" />

<img width="844" height="867" alt="image" src="https://github.com/user-attachments/assets/1b32710b-63f5-456f-b697-0ffff876b854" />


