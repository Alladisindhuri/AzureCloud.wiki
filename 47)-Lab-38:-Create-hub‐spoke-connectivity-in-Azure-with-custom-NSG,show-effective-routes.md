Create hub-spoke connectivity in Azure with custom NSG,show effective routes

## Create an Virutal Machine in Hub compartment

1. Click on Virtual machines. Click on create. Click on Virtual Machine from dropdown.

<img width="1896" height="877" alt="image" src="https://github.com/user-attachments/assets/f0337755-850b-4227-a0a2-18172c97701d" />

<img width="1898" height="967" alt="image" src="https://github.com/user-attachments/assets/570a95fe-6263-4aa2-81c1-fbf5e99147e4" />

2. Enter basic information details. Click Next.

<img width="759" height="1069" alt="image" src="https://github.com/user-attachments/assets/acd1bf8a-7412-4f4a-8c0d-735efb53e659" />

3. Go to Network. 

<img width="1914" height="869" alt="image" src="https://github.com/user-attachments/assets/ba50fe7b-3818-4d52-8c2e-1b1490b69f35" />

4. Click on Next add tags. Click on review and creat. Review all the details. Click on Create.

<img width="1832" height="785" alt="image" src="https://github.com/user-attachments/assets/d54756c3-8c4e-4976-a114-04b8208c3fca" />

## Create Virtual Machine for Flip_app and Skillup_app

<img width="1916" height="760" alt="image" src="https://github.com/user-attachments/assets/c567e440-ad76-4f79-b5f5-9256cc203603" />

<img width="1917" height="868" alt="image" src="https://github.com/user-attachments/assets/0938b2cd-9214-4b29-8b27-905b399b0d49" />

<img width="1913" height="819" alt="image" src="https://github.com/user-attachments/assets/6a1e212c-bf4d-4815-91f5-9ec88dc50268" />


## Peering

### Hub Vnet peering
1. Go to All Services -> Networking -> Virtual Networks -> Click on required vnet(here Hub-Vnet).

<img width="1911" height="853" alt="image" src="https://github.com/user-attachments/assets/b215ce4b-ffc8-42fc-b1b9-fe3967ccea9a" />

<img width="1906" height="873" alt="image" src="https://github.com/user-attachments/assets/f6587e9f-a434-4077-b654-cd072135b4c8" />

2. Click on Add. 

<img width="828" height="868" alt="image" src="https://github.com/user-attachments/assets/3ccd7bdc-ea27-4656-be41-7446e068c82b" />

3. Click on Add.

<img width="796" height="870" alt="image" src="https://github.com/user-attachments/assets/242722a4-30d7-44e1-98bb-8c7c74e051bf" />

<img width="1915" height="865" alt="image" src="https://github.com/user-attachments/assets/904079a4-0734-46c2-9ec1-2589e524ea68" />

<img width="1855" height="875" alt="image" src="https://github.com/user-attachments/assets/1a8143b7-339d-476a-bdfd-2bfdd7f9ff7c" />

4. Hub to Skillup Peering

<img width="663" height="856" alt="image" src="https://github.com/user-attachments/assets/be37cbd6-7311-4bf0-93d3-1d6756e2ee72" />

<img width="1915" height="871" alt="image" src="https://github.com/user-attachments/assets/60c2bba9-1a50-4da1-bee6-2e73b2d6de76" />

<img width="1905" height="865" alt="image" src="https://github.com/user-attachments/assets/5887bb9e-e1e9-47d0-b324-b1d0457d1517" />

### Network Watcher

<img width="609" height="551" alt="image" src="https://github.com/user-attachments/assets/3e976db2-c469-40df-b175-4a3b05747c1f" />

## Connectivity

1. In networking, Network watcher -> Network Diagnostic tools -> Connection Troubleshoot


<img width="1912" height="860" alt="image" src="https://github.com/user-attachments/assets/b1241739-8e15-4c0d-92f5-e56a50ad00e1" />


2. Click on Run Diagnostics.

Hub to Flip:

<img width="1915" height="866" alt="image" src="https://github.com/user-attachments/assets/a3854ef6-1f6e-47d4-9096-ab7b240d9918" />

<img width="1915" height="863" alt="image" src="https://github.com/user-attachments/assets/1660f75a-3f84-4f35-bafb-9046957203cb" />

<img width="1919" height="761" alt="image" src="https://github.com/user-attachments/assets/c6a33d03-f14c-4f94-a93b-087675d77017" />

<img width="1919" height="812" alt="image" src="https://github.com/user-attachments/assets/a1f7f730-ca7b-4ed8-94f7-dc52d2110727" />

Hub to Skillup:

<img width="1911" height="870" alt="image" src="https://github.com/user-attachments/assets/6d090563-2fad-4f0d-a838-bd50995a3d2e" />

<img width="1907" height="839" alt="image" src="https://github.com/user-attachments/assets/9a04e0e4-b0af-4fe7-b024-571782ac5e30" />

<img width="1910" height="869" alt="image" src="https://github.com/user-attachments/assets/91d83daa-2ccf-46de-a13c-7f592d91aa02" />


For Hub to spoke through System route connection was successful.

<img width="1915" height="876" alt="image" src="https://github.com/user-attachments/assets/cf153c15-b681-4571-9bd2-fc6c2ef80b71" />



