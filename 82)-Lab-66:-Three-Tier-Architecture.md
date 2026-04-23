# 3 Tier Architecture

### Vnets

* I have already two Vnets( hubVnet(actually should be in Hub subscription), FlipVnet(Flip Subscription), Since ours is not an enterprise edition we only have one subscription)).
* In Hub_Vnet i already have bastion/HubServer VM to login into the flip app VM.

* In Flip_Vnet, where we have to application resides. we do a three tier architecture setup.
### Subnets
* As part of three tier architecture, we need to create 3 subnets.
1. Web Subnet
2. App Subnet
3. DB Subnet.

* I already have a Flip_Subnet. I will consider this as my Flip_app_subnet.

<img width="887" height="876" alt="image" src="https://github.com/user-attachments/assets/9a0b7209-b32f-48d1-839f-a37b8b125231" />

* I will now create web_Subnet and DB_Subnet.

<img width="1348" height="827" alt="image" src="https://github.com/user-attachments/assets/a546cbe1-2986-43ac-b3eb-3984c4862027" />

<img width="1378" height="852" alt="image" src="https://github.com/user-attachments/assets/6a1a7d9a-2253-47b1-ad20-b04219d03814" />

### NSGs

* Hub_Public Subnet already has a NSG( Hub-Network-Security-Group

<img width="1905" height="819" alt="image" src="https://github.com/user-attachments/assets/cfaf09c9-1a63-407d-81b9-d61dd29329cc" />

<img width="1380" height="827" alt="image" src="https://github.com/user-attachments/assets/543df926-bf57-4b75-ad6d-3a5367fd804b" />

* Flip_Subnet also has NSG attached.

* Now create NSGs for Web and DB Subnet.

<img width="952" height="869" alt="image" src="https://github.com/user-attachments/assets/40ac4c39-6bc0-4574-a109-276e67f12d6e" />

<img width="866" height="851" alt="image" src="https://github.com/user-attachments/assets/28c51f0d-2c7f-4d1c-af78-599d88db1d59" />

* Now attach the NSGs to Subnets.
<img width="1372" height="822" alt="image" src="https://github.com/user-attachments/assets/7408f2fa-4141-4a33-9ac9-25aa82807ae1" />

NSGs Rules:
<img width="1368" height="806" alt="image" src="https://github.com/user-attachments/assets/7b86b454-3b3f-4791-9530-de9d97185a09" />

<img width="1917" height="857" alt="image" src="https://github.com/user-attachments/assets/a13ea0c0-2b03-4f5f-9cb6-4319cd68b8fa" />

<img width="1912" height="873" alt="image" src="https://github.com/user-attachments/assets/9a84fb3b-e9b2-441b-8184-0cdaa84814b0" />

<img width="1917" height="875" alt="image" src="https://github.com/user-attachments/assets/3b5dfb23-d8c8-47af-aef7-51b60bd19c86" />

We have added appropriate NSG rules for all Subnets.

### Route Tables

* For Flip_Subnet, Flip_App_RT is already created and attached.

* Now lets create RT for Web_Subnet and DB Subnet.

<img width="886" height="874" alt="image" src="https://github.com/user-attachments/assets/a0dab987-9f37-4a7a-8c4e-c0ac86ef8d2e" />

<img width="822" height="614" alt="image" src="https://github.com/user-attachments/assets/2e05f090-b4d5-4b2b-8be6-d8500af819e0" />

<img width="1919" height="722" alt="image" src="https://github.com/user-attachments/assets/d0514ebc-3139-46b2-8505-1e25e360ff2b" />

* Associate These RTs to Subnets.

<img width="1372" height="752" alt="image" src="https://github.com/user-attachments/assets/7b8822e9-350e-4f02-aab7-baa7244c9f41" />


## Install the Application server

1. Login to Bastion server and jump to the App server.
2. Install application in VM.
<img width="655" height="222" alt="image" src="https://github.com/user-attachments/assets/8c02ffb9-2e32-42df-8085-381358d749df" />

## Create Application Gateway
1. Click on All Services. Search for Application Gateways.

<img width="1896" height="873" alt="image" src="https://github.com/user-attachments/assets/98b61dc2-f2e9-4677-b1c3-6b4c79c15c17" />

2. Select Application Gateways in Loadbalancers and Click on Create.

<img width="1896" height="872" alt="image" src="https://github.com/user-attachments/assets/b34e3c0d-30a0-4da6-b3d9-231cf9b33e0a" />

<img width="1541" height="732" alt="image" src="https://github.com/user-attachments/assets/86400535-d71d-45b8-9109-6e02473b6511" />

3. Select Resource Group, Select Tier as standard.

<img width="1896" height="861" alt="image" src="https://github.com/user-attachments/assets/13831ae3-3a6d-47bd-854f-95f7df3a97bd" />

<img width="1735" height="878" alt="image" src="https://github.com/user-attachments/assets/042bcaea-8887-4242-a3f7-d188a4097557" />

<img width="1915" height="779" alt="image" src="https://github.com/user-attachments/assets/e66c2164-6ca9-4686-9089-efde47ad2f6d" />

4. Click on Backend. Click on Add a Backend Pool.

<img width="1917" height="870" alt="image" src="https://github.com/user-attachments/assets/5fecd749-3d3c-440b-9bd3-d7641dad83e9" />

5. Click on Add.

<img width="1919" height="497" alt="image" src="https://github.com/user-attachments/assets/8c3d126a-c2aa-4c06-b99d-c42c3720aa1e" />

6. Click on Configuration.

<img width="1905" height="851" alt="image" src="https://github.com/user-attachments/assets/17211488-ed0b-466c-97ba-55735134ab73" />

7. Click on Add Routing Rule.

<img width="1919" height="873" alt="image" src="https://github.com/user-attachments/assets/e049e001-eb77-412a-a1c4-a40eeb6bbbfc" />

8. Click on Backend Targets. Select Backend Targets.

9. Click on Add new in Backend Settings. 

<img width="796" height="831" alt="image" src="https://github.com/user-attachments/assets/58b8c92f-603f-4335-a086-c9f92b3e742f" />

10. Click on ADD

<img width="1916" height="869" alt="image" src="https://github.com/user-attachments/assets/7d9f0f10-7fc5-49bc-a546-eceba0e4ebe0" />

11. Click on Add.

<img width="1919" height="759" alt="image" src="https://github.com/user-attachments/assets/9b9d8e4c-0f67-4973-bfee-3717f40a7d8f" />

12. Add Tags and click on Review and Create.

<img width="881" height="858" alt="image" src="https://github.com/user-attachments/assets/35e413d3-b85a-4a71-8e4b-a2ebd852da6e" />

13. Click on Create.

<img width="1719" height="839" alt="image" src="https://github.com/user-attachments/assets/9dd51552-6116-45a0-b8aa-c5a320532acc" />

14. Click on Monitoring. Click on Backend Health.

<img width="1853" height="839" alt="image" src="https://github.com/user-attachments/assets/0ce47709-e8a9-4b5b-92cd-49f5b20a5267" />

15. Click on Troubleshoot. Run diagnostics.
<img width="1367" height="854" alt="image" src="https://github.com/user-attachments/assets/bb1ee8ef-24da-4f58-95a3-2572eb06273c" />
<img width="1104" height="294" alt="image" src="https://github.com/user-attachments/assets/ebceacc6-b897-4aec-8a26-75af19aafeab" />
<img width="1911" height="881" alt="image" src="https://github.com/user-attachments/assets/f68c18c0-d818-4272-8c1c-f557f30a5cc4" />
<img width="1784" height="727" alt="image" src="https://github.com/user-attachments/assets/a2930227-657c-4f27-b8c9-8d503b728b3a" />

16. Check the firewall of the instance.






