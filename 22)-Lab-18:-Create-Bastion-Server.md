

## Steps To Create Bastion Server
"
1. Login to the Azure account. Open Azure Subscription 1(in Real time Hub-Subscription). Click on "Create". Fill the Resource Group name, Region. Click on Next. Give the Tags. Click on "Review and Create". Then Click on "Create".(If you dont have a Resource created for Bastion Server.)

<img width="1916" height="874" alt="image" src="https://github.com/user-attachments/assets/c357c080-7f86-417d-8c6f-5fa75ea7c015" />

<img width="1899" height="776" alt="image" src="https://github.com/user-attachments/assets/a2472c41-d3d5-4e32-b07b-e2446819bcd8" />

<img width="1474" height="736" alt="image" src="https://github.com/user-attachments/assets/5b820482-be32-44b2-ae00-b88ba7ff0799" />

<img width="1902" height="802" alt="image" src="https://github.com/user-attachments/assets/ec13c058-feac-4eb8-9c75-fbf8f842d6d6" />

2. Click on All Services. Click on "Compute". Click on "Virtual Machines".

<img width="1918" height="875" alt="image" src="https://github.com/user-attachments/assets/40f5f6d2-5c57-4b7d-8baf-9fc07076c795" />

<img width="1918" height="846" alt="image" src="https://github.com/user-attachments/assets/879f22d9-bb63-4919-bec8-90b36fd0ce2f" />

3. Click on "Create". Click on "Virtual Machine" from the Dropdown. Create Virtual Machine Form will appear.

<img width="1918" height="871" alt="image" src="https://github.com/user-attachments/assets/0e30ff83-76f1-4ed4-a6c8-93dce3c73ccf" />

<img width="1918" height="872" alt="image" src="https://github.com/user-attachments/assets/ab09772c-073e-4121-ac3c-8a9639bc65ff" />

4. Select desired RG( Hub-Compute-And-Storage-RG), In instance Details give Virtual Machine name like Bastion-Server, Region, Availability Zone, Security type as Standard, Image.

<img width="1898" height="963" alt="image" src="https://github.com/user-attachments/assets/01cf6464-e8f8-4acb-b08a-ceeb32dfcddb" />

<img width="1914" height="867" alt="image" src="https://github.com/user-attachments/assets/78b88655-f393-4c65-8728-29bcaed85f1e" />


5. In authentication type, select password. Provide username password.

<img width="1915" height="874" alt="image" src="https://github.com/user-attachments/assets/6de7aa7d-655d-477f-9c25-74af28ed9de3" />

<img width="1890" height="867" alt="image" src="https://github.com/user-attachments/assets/be8c1eb3-a174-4941-a82a-38d5daa93ad6" />

<img width="1918" height="792" alt="image" src="https://github.com/user-attachments/assets/24277a8c-e175-478d-9367-00367fd6536b" />

6. Click on Next. In networking, select virtual network(hub-vnet), subnety as hub-public-subnet,public ip, NIC Network security group. select checkbox true for Delete public ip and NIC when VMs are deleted.

<img width="1891" height="880" alt="image" src="https://github.com/user-attachments/assets/81b53be6-d4a6-46bd-8471-6517578c73ac" />


<img width="1908" height="843" alt="image" src="https://github.com/user-attachments/assets/b6053780-35ab-473f-8a90-251ef0abaf1a" />

7. Click on next go to Monitoring page. Click on next

<img width="1886" height="851" alt="image" src="https://github.com/user-attachments/assets/2bf700ec-0c04-492d-ae32-6784958045f2" />

<img width="1896" height="846" alt="image" src="https://github.com/user-attachments/assets/61fafd4c-f984-473c-96fc-e2073e69cc0f" />

8.  Click on Tags. enter tags. Click on Review and Create. Then Click on create.

<img width="1905" height="821" alt="image" src="https://github.com/user-attachments/assets/dd7c32fa-4804-405c-b78b-403309346442" />


<img width="1887" height="820" alt="image" src="https://github.com/user-attachments/assets/44627121-3f6a-4482-9138-ab5e55f159bb" />


<img width="1918" height="873" alt="image" src="https://github.com/user-attachments/assets/ccd18201-179f-414a-8d28-7cc502166546" />

<img width="1551" height="412" alt="image" src="https://github.com/user-attachments/assets/807249b8-2eb3-48ac-808e-cc8e250f2bd7" />


Steps to login to Bastion Server in Putty

1. Open Putty.
2. Enter the public Ip in the host name. Open and enter username and password

<img width="1290" height="999" alt="image" src="https://github.com/user-attachments/assets/4b383fd4-7c2e-4c00-a474-bff1b96d8f73" />
