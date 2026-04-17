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

6. Click on Create.

<img width="1907" height="574" alt="image" src="https://github.com/user-attachments/assets/28a12051-ec1d-49e9-bc4d-7b028636f1cd" />

<img width="1915" height="752" alt="image" src="https://github.com/user-attachments/assets/b07fbc6e-cf8a-493e-91bf-d2e0edc67fe2" />

Properties:

<img width="1914" height="715" alt="image" src="https://github.com/user-attachments/assets/c5a6390e-ef7b-4a57-84f6-d5d78dd8fbd3" />

DNS:

<img width="1895" height="860" alt="image" src="https://github.com/user-attachments/assets/d1d86865-c98e-4783-80b5-31fe955456bc" />

## Steps to create Service Account user creation for Blob Storage:

1. Go to Microsoft Entra ID.

2. Click on Default Directory -> Manage-> App Registrations

<img width="1919" height="805" alt="image" src="https://github.com/user-attachments/assets/21885a58-b100-4dc0-8209-dd53828d93dd" />

3. Click on New Registration. Fill name and select Single Tenant only.

<img width="919" height="858" alt="image" src="https://github.com/user-attachments/assets/2ca1d362-d26a-44e9-9d4e-04dff06e752e" />

4. Click on Register.

<img width="1893" height="827" alt="image" src="https://github.com/user-attachments/assets/57e21462-2089-411e-8c7f-32411d87a8e8" />

We have created a service account user. Now we need to give access to storage access to this user through policies.

5. Click on Manage -> Certificates and secrets.

<img width="1919" height="854" alt="image" src="https://github.com/user-attachments/assets/29ea6d27-4f34-44ec-9175-7b53afc6ea39" />

6. Click on New Client Secret Id. Click on add.

<img width="1919" height="873" alt="image" src="https://github.com/user-attachments/assets/b60e8de6-014e-4335-9954-fde434bfd2dd" />
<img width="1899" height="822" alt="image" src="https://github.com/user-attachments/assets/019cc92c-e5e7-4867-8c07-9e222ddd6f55" />

Application (Client ID): fbcb5358-e0ed-445a-8451-f84f8295b2b1
Tenant ID: 3210b777-0356-4d87-9729-b3b6e2970c20
Client Value: 4-38Q~NGtZEI0gSqzXk_ITSAvQmzJLQe6NqUpahj
Secret: a87eff0e-d343-4d96-a812-335ca30ee055

IAM permissions for SA account:
1. Go to Storage accounts -> blob storage -> IAM access.

<img width="1665" height="900" alt="image" src="https://github.com/user-attachments/assets/9d3ea365-43e3-4791-8038-5cef7a18baf4" />
<img width="1633" height="806" alt="image" src="https://github.com/user-attachments/assets/c723f6cc-864f-4ccc-a449-afd51693a0c8" />

2. Click on Add Role Assignment. Search for blob. Select required role like blob data owner.

<img width="1919" height="779" alt="image" src="https://github.com/user-attachments/assets/1b5dc277-3460-448f-b933-eb89fe13897e" />
 
3. Click on Next. Select User,group,member.
<img width="1919" height="871" alt="image" src="https://github.com/user-attachments/assets/e717626a-0f2c-446c-94a9-c01f869bfe9c" />

4. Search for the created user.Click on select. Click on next.

<img width="1518" height="875" alt="image" src="https://github.com/user-attachments/assets/2879825e-70a5-4b65-89d0-4afb45a42f53" />

5. Click on Review and Create.

<img width="1589" height="751" alt="image" src="https://github.com/user-attachments/assets/4c613354-3a44-467a-8188-8f289a389379" />

<img width="1843" height="810" alt="image" src="https://github.com/user-attachments/assets/99858ec1-8015-4894-a267-9a0d8ad6544e" />

In Server:

1. Login to server. Execute below commands to authenticate the user.

Application (Client ID): fbcb5358-e0ed-445a-8451-f84f8295b2b1
Tenant ID: 3210b777-0356-4d87-9729-b3b6e2970c20
Client Value: 4-38Q~NGtZEI0gSqzXk_ITSAvQmzJLQe6NqUpahj
Secret: a87eff0e-d343-4d96-a812-335ca30ee055

az login --service-principal \
  -u fbcb5358-e0ed-445a-8451-f84f8295b2b1 - Application client ID \
  -p 4-38Q~NGtZEI0gSqzXk_ITSAvQmzJLQe6NqUpahj - Client Value\
  --tenant 3210b777-0356-4d87-9729-b3b6e2970c20 - tenant ID
```
az login --service-principal \
  -u fbcb5358-e0ed-445a-8451-f84f8295b2b1 \
  -p 4-38Q~NGtZEI0gSqzXk_ITSAvQmzJLQe6NqUpahj \
  --tenant 3210b777-0356-4d87-9729-b3b6e2970c20
```

<img width="678" height="445" alt="image" src="https://github.com/user-attachments/assets/0ac671f3-fffe-4484-8900-84fa6d6f18b3" />

* Run below command to verify login
```
az account show 
```
<img width="992" height="801" alt="image" src="https://github.com/user-attachments/assets/fd5c0af5-e1c6-4f16-b02e-0f8c9dedfac6" />

* Verify DNS resolves to Private endpoint.

```
nslookup flipblobstorage.blob.core.windows.net

```

<img width="1143" height="898" alt="image" src="https://github.com/user-attachments/assets/c4abe626-f297-4a97-8c66-04f9654d21ea" />

<img width="1903" height="858" alt="image" src="https://github.com/user-attachments/assets/0a81d307-0dd6-46c0-8e64-f8bb106ba0ab" />

* To see the list of blob containers

```
az storage container list --account-name flipblobstorage --auth-mode login

```
<img width="1117" height="80" alt="image" src="https://github.com/user-attachments/assets/da8b4d29-55ad-4786-ba07-17a792a1f52e" />

As there are no containers created it is showing empty array.

* Create container. Below are commands.
```
az storage container create \
  --account-name flipblobstorage \
  --name mycontainer \
  --auth-mode login
```

<img width="1131" height="387" alt="image" src="https://github.com/user-attachments/assets/50b30724-6628-4526-b172-31fafd44f201" />

* Create a test file and upload it,
```
echo "Hello from Private VM via Private Endpoint" > test.txt
```
<img width="917" height="154" alt="image" src="https://github.com/user-attachments/assets/8c93a92f-de7d-4f0b-ac75-ff359b77dda0" />

* Upload to blob storage, use below command

```
az storage blob upload \
  --account-name flipblobstorage \
  --container-name mycontainer \
  --name test.txt \
  --file test.txt \
  --auth-mode login
```

<img width="997" height="455" alt="image" src="https://github.com/user-attachments/assets/d4aa6708-8c17-4c26-a3ab-97c6e4c393f0" />

* Download the file,
```
az storage blob download \
  --account-name flipblobstorage \
  --container-name mycontainer \
  --name test.txt \
  --file downloaded-downloadtest.txt \
  --auth-mode login
```

<img width="1142" height="1021" alt="image" src="https://github.com/user-attachments/assets/461bc847-f477-428e-90d0-672012aeab61" />

<img width="863" height="1021" alt="image" src="https://github.com/user-attachments/assets/9b8c3fe3-5dd2-4fd0-a613-6fcd0081937e" />

* Now check in Console if the container is created and also file is uploaded.

* Go to all services -> blob Storage ->go to the flipblobstorage -> Data Storage -> Containers.

<img width="1874" height="820" alt="image" src="https://github.com/user-attachments/assets/7923d077-4de9-422e-bdf2-e1121d266ebb" />

<img width="1855" height="797" alt="image" src="https://github.com/user-attachments/assets/04c59476-bd39-4ee2-956b-d55a6f02aa7a" />
