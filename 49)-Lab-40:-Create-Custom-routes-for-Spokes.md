# Create Route Tables

Hub Vnet route Table for public subnet:

<img width="1910" height="862" alt="image" src="https://github.com/user-attachments/assets/c9ae4788-6a0b-4753-886e-3ee9f0933eaf" />

## Effective routes of Hub:
1. Go to VM, settings -> Networking -> Click on Network interface. 

2. In network interface menu, Help -> Effective routes.

<img width="1906" height="952" alt="image" src="https://github.com/user-attachments/assets/d11c9c9d-a814-4569-8109-134385b5d5fa" />

* Flip_App Subnet: It has no custom route table.( It uses only system routes)

<img width="1918" height="861" alt="image" src="https://github.com/user-attachments/assets/10af767d-bfe1-4f30-91b6-394d40572066" />

* Skillup_App subnet: It has no custom route table.( It uses only system routes)

<img width="1913" height="865" alt="image" src="https://github.com/user-attachments/assets/01171867-c425-4f66-a565-fed1de7c08ed" />

## Now Create route tables for Flip_app and Skillup_app

### Create Route table for Flip_app

1. Go to Route tables. Click on Add new. Select RG and also name the route table.

<img width="1912" height="869" alt="image" src="https://github.com/user-attachments/assets/1363a96a-0076-4448-a428-35d59311aa7c" />

<img width="949" height="889" alt="image" src="https://github.com/user-attachments/assets/3e37387a-e782-48df-89a3-530c04450139" />

2. Click on Create.

<img width="1910" height="857" alt="image" src="https://github.com/user-attachments/assets/74c0ddba-caeb-4120-91ab-9b2918d30228" />

> To create through Terraform.

<img width="1902" height="1015" alt="image" src="https://github.com/user-attachments/assets/16b02c84-b991-4167-89c7-775c8f2ad91c" />

#### Create Route rules for Flip_App

1. Click om Flip_APP_RT. Click on settings. Click on "Routes". Click on "Add". 

2. Give Name, Destination type, Destination address(Ip address), Next hop type, Next hop address. Click on Add.

<img width="1919" height="863" alt="image" src="https://github.com/user-attachments/assets/fa00c586-bc49-46ef-84c4-69650054fc9e" />
 
> To add route rules through terraform

<img width="1910" height="857" alt="image" src="https://github.com/user-attachments/assets/82d5f462-a6b1-4a3e-86e8-20a42e0684b3" />

<img width="1516" height="992" alt="image" src="https://github.com/user-attachments/assets/d7b458d8-0cde-4deb-a8d7-2d6b06852df2" />


#### Associate this Route table to subnet.
1. Open Flip_app_rt and click on subnets in left side menu. Click on Associate. Then select the required subnet. Click on Ok.

<img width="1914" height="875" alt="image" src="https://github.com/user-attachments/assets/a5ca737e-b2fd-4223-8553-01d897e6bc18" />
 
2. Through terraform. add the required code and run terraform apply.

<img width="1913" height="867" alt="image" src="https://github.com/user-attachments/assets/4dc4438e-65fa-4f54-8564-79f3dde2630f" />

> Create Route Table and Route rules and associate it to subnet for Skillup

<img width="1384" height="988" alt="image" src="https://github.com/user-attachments/assets/8a670924-43d6-4052-852d-74a7a99f4928" />

> Skillup_app_rt is created.

<img width="1919" height="973" alt="image" src="https://github.com/user-attachments/assets/34ee24e3-ea4e-468d-9a78-5fba5929c420" />

> Now add route rules in Route table.

<img width="1389" height="995" alt="image" src="https://github.com/user-attachments/assets/59445506-8ed1-4295-8ceb-1c0ccf259a25" />

<img width="1913" height="863" alt="image" src="https://github.com/user-attachments/assets/2b8977e1-01b1-49ee-bbcd-60874f7179b4" />

> Associate Route table tio subnet of Skillup app

<img width="1405" height="975" alt="image" src="https://github.com/user-attachments/assets/604bcf9f-a71d-42a8-ad49-6f5d6273dfda" />

<img width="1913" height="863" alt="image" src="https://github.com/user-attachments/assets/66317c6b-9b13-43ba-a675-f676fd207bb4" />


