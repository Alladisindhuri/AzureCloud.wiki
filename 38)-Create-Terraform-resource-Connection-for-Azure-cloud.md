# Create Terraforn tf file

1. Search for Azure terraform.tf code in google.

2. Copy pase the code in azure-terraform.tf file and save it. Commit changes to Github.

<img width="1024" height="782" alt="image" src="https://github.com/user-attachments/assets/ae20f260-8daf-40a4-8993-bc6e2d8cc23d" />


Create Provider.tf file

1. In VS Code, create provider.tf file. Search for Provider.tf code in google. copay and paste in Provider.tf file.

1. to get tenant_id, Go to Azure, Click on Navigational menu, click on Microsoft entra id. Now copy tenant_id and paste it in VS code against tenant_id.

<img width="1548" height="831" alt="image" src="https://github.com/user-attachments/assets/26825031-cf24-49b3-9672-d6aacaffbcfa" />

<img width="1918" height="841" alt="image" src="https://github.com/user-attachments/assets/95103b37-8ca3-4881-a6e7-6461a0a27b05" />

2. For Subscription id, Go to Azure cloud, Click on navigational Menu, Click on All Services,Click on Management and Governance, Click on Subscriptions. Copy the subscription id for the required subscription.

<img width="1917" height="861" alt="image" src="https://github.com/user-attachments/assets/981b7749-33e9-46ad-ac86-e5976b2883fe" />

<img width="1918" height="832" alt="image" src="https://github.com/user-attachments/assets/2eb5d8ff-90f9-4bf9-b333-a232e1b0b774" />

3. Click on All services -> Identity -> Microsoft Entra ID.  

<img width="1881" height="843" alt="image" src="https://github.com/user-attachments/assets/ad07aa9b-ffb6-438e-a127-60b54eb45c74" />

<img width="1882" height="824" alt="image" src="https://github.com/user-attachments/assets/b4490153-689e-46a2-9c3e-66f3253257b8" />

4. Click on the link and it goes to entra.microsoft.com
<img width="1919" height="850" alt="image" src="https://github.com/user-attachments/assets/d9076c10-0bb0-48ae-8294-25e1f69f00ff" />

5. Click on App Registrations -> New Registration. Give name, select single tenant and click on register.

<img width="1890" height="870" alt="image" src="https://github.com/user-attachments/assets/bdbec21b-0a27-4c88-bfed-4ad0b1f81a0d" />

<img width="1683" height="861" alt="image" src="https://github.com/user-attachments/assets/40cd55f6-6ccd-4cfa-9563-950c3400b310" />

6. Click on All Applications to see the registrations.

<img width="1899" height="797" alt="image" src="https://github.com/user-attachments/assets/7946316e-e905-40be-ad28-28e0c2596eca" />

7. Click on the User we have created.

<img width="1878" height="854" alt="image" src="https://github.com/user-attachments/assets/9c53e109-e795-4a3a-8601-59c9243ef391" />

8. Click on Certificates and secrets. click on client secrets and click on new client secret button. Provide description and expires ( usually we select 365 days)

<img width="731" height="811" alt="image" src="https://github.com/user-attachments/assets/f865205e-5271-425f-865b-2d19f8ba86be" />


<img width="731" height="811" alt="image" src="https://github.com/user-attachments/assets/69aee5df-95cb-4355-8fee-1afade16e9b3" />

<img width="1919" height="834" alt="image" src="https://github.com/user-attachments/assets/9fa1f66b-7805-4207-a9b7-d62f0f66e2e2" />

9. In VS Code, Client sceret is Value.

<img width="1918" height="833" alt="image" src="https://github.com/user-attachments/assets/2d5f51f2-0697-436e-ae91-857452b9acd6" />

10.  Client Id is Application (client) ID.

<img width="1900" height="852" alt="image" src="https://github.com/user-attachments/assets/1ba01258-3b0f-4ab5-8ab5-083aa6c541ca" />

### Providing roles to the SA user which we have created above

1. Go to portal.azure.com
2.All Services -> Management and Governance. Click on Subscription. Go to the required subscription.
3. Click on Access Control IAM. Click on ADD and Click on Add role Assignment.
<img width="1904" height="864" alt="image" src="https://github.com/user-attachments/assets/f8c22157-7a1d-4a67-a95c-da486d8041cc" />

<img width="1916" height="853" alt="image" src="https://github.com/user-attachments/assets/59f59ffd-bd87-42ee-b18c-19d4e608d2ec" />

4. Click on Priviledged Admistrator role. Select Contributor and click on Next.

<img width="1910" height="693" alt="image" src="https://github.com/user-attachments/assets/5c3c379f-bb32-417a-a7bf-5baab3e67023" />

<img width="1912" height="872" alt="image" src="https://github.com/user-attachments/assets/0ceaca2f-965c-4c2d-b45f-d1f7524cb763" />

5. Click on Select Members

<img width="1752" height="849" alt="image" src="https://github.com/user-attachments/assets/2d2665ea-81ea-4e31-b528-4442e0458608" />

<img width="1771" height="848" alt="image" src="https://github.com/user-attachments/assets/2d67ac2d-26c2-4dcb-9a2e-1d49b97763c1" />

6. Click on Review + Assign. 

<img width="1315" height="867" alt="image" src="https://github.com/user-attachments/assets/4ccb9437-2bf3-4e23-9c44-3537a2ba2d61" />


### Initialize the terraform

1. Go to VS Code. Open Integrated Terminal. Open Git Bash.

2. Initialize the terraform by using command terraform init.

<img width="1817" height="973" alt="image" src="https://github.com/user-attachments/assets/6a7cc0ce-a0a2-4d19-88d8-e90d216ab162" />

3. Now create a .gitignignore file and add .terraform/ file and also add provider.tf file( Since we have client secret in the provider git doestnot push the code, so add provider. tf to gitignore.)

<img width="1817" height="973" alt="image" src="https://github.com/user-attachments/assets/36583d33-b634-44ec-b455-86201497cd36" />

<img width="1581" height="783" alt="image" src="https://github.com/user-attachments/assets/cd1f019e-9e52-4e0d-be56-8b1cf36a2d0e" />

## Creating Resource Group in Azure:
1. Create a new resourcegroup.tf file.

2. Search for resouce block in Copiolot and paste it in the new resource group file. Give the resource group name, location, tags.

<img width="1495" height="890" alt="image" src="https://github.com/user-attachments/assets/8bfafd85-21a7-4250-b52b-840d9e68bee9" />

3. Run command terraform plan.

<img width="1844" height="950" alt="image" src="https://github.com/user-attachments/assets/83c60efa-3471-469f-a3b9-d3a354b144bd" />

4. Now run Terraform apply.

<img width="1791" height="953" alt="image" src="https://github.com/user-attachments/assets/14f30a95-ee80-4740-b76f-f27f95c6df89" />

<img width="1905" height="848" alt="image" src="https://github.com/user-attachments/assets/e44da986-47bc-4a03-be0a-4cf302ae5c02" />

<img width="1700" height="927" alt="image" src="https://github.com/user-attachments/assets/59a53fd5-e02f-4e8c-b36c-c87e5174b5a4" />

<img width="1912" height="864" alt="image" src="https://github.com/user-attachments/assets/883a6def-61de-42c2-ba85-c563ae155e7b" />


5. 




