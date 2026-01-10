# Create a firewall rule which allow incoming traffic from 192.168.0.0/16 on port 8437/TCP excluding 192.168.0.0/24

## Goal
* We want to allow incoming traffic from 192.168.0.0/16 on port 8437/TCP excluding 192.168.0.0/24
* We create a Inbound Rule to allow 192.168.0.0/16 on port 8437/TCP excluding 192.168.0.0/24

## CIDR Breakdown
We want:
- From 192.168.0.0/16 (covers 192.168.0.0 – 192.168.255.255)
- Exclude: 192.168.0.0/24 (covers 192.168.0.0 – 192.168.0.255)

## Deny 192.168.0.0/24 and give a higher Priority and allow 192.168.0.0/16 and give a lower priority. In Azure higher priority rule executes first which acheives our condition.

### Deny 192.168.0.0/24 and give a higher Priority
1.  Click on Navigational Menu/burger Menu
2. Click on All Services
3. Click on Networking.
4. In Network Security Section, click on "Network Security Groups".

<img width="1900" height="968" alt="image" src="https://github.com/user-attachments/assets/cd2cb4bd-9c7b-4e3b-ae65-6091c0ecd549" />

5. Click on NSG( where we need to create rules)

<img width="1900" height="865" alt="image" src="https://github.com/user-attachments/assets/9cd460d1-32cf-496c-a25d-c6ca4dfce264" />

<img width="1868" height="871" alt="image" src="https://github.com/user-attachments/assets/e3569e25-8701-4517-ad5a-6af9da5ee5a9" />

* edit the port(from 8347 to 8437)

<img width="1905" height="851" alt="image" src="https://github.com/user-attachments/assets/37bddca0-50a0-4963-9cc2-c3282c6f139f" />




6. Click on Settings. Now click on Inbound Security rules. click on Add.

7. Now Select 
* Source as Ip address
* IP address Range: 192.168.0.0/24
* Destination : Port 8437
* Protocol : TCP
* Action: Deny
* Priority: 920

<img width="1913" height="886" alt="image" src="https://github.com/user-attachments/assets/28d702b7-3d24-4f2c-b1c5-f89f291139a5" />

<img width="1919" height="854" alt="image" src="https://github.com/user-attachments/assets/937ad71a-e051-4e2b-b5dd-400b40e77fe6" />

<img width="1914" height="867" alt="image" src="https://github.com/user-attachments/assets/eea788e4-6d53-4a56-83e6-36632df1bac3" />

## Allow 192.168.0.0/16 with a lower priority.

1.  Click on Navigational Menu/burger Menu
2. Click on All Services
3. Click on Networking.
4. In Network Security Section, click on "Network Security Groups".

<img width="1900" height="968" alt="image" src="https://github.com/user-attachments/assets/cd2cb4bd-9c7b-4e3b-ae65-6091c0ecd549" />

5. Click on NSG( where we need to create rules)

<img width="1900" height="865" alt="image" src="https://github.com/user-attachments/assets/9cd460d1-32cf-496c-a25d-c6ca4dfce264" />

<img width="1868" height="871" alt="image" src="https://github.com/user-attachments/assets/e3569e25-8701-4517-ad5a-6af9da5ee5a9" />

edit port(i.e from 8347 to 8437)

<img width="1892" height="868" alt="image" src="https://github.com/user-attachments/assets/6b31e6f6-1f7d-4196-a090-6d72b09f4b1a" />

<img width="1897" height="861" alt="image" src="https://github.com/user-attachments/assets/b46515cb-3be7-41b2-8a0a-56a18463f123" />


6. Click on Settings. Now click on Inbound Security rules. click on Add.

7. Now Select 
* Source as Ip address
* IP address Range: 192.168.0.0/16
* Destination : Port 8437
* Protocol : TCP
* Action: Allow
* Priority: 950

<img width="1909" height="910" alt="image" src="https://github.com/user-attachments/assets/e1adb9bd-4274-48dc-8835-6984c79f2335" />

Note: By carefully selecting priority we have achieved the above requirement through Allow and Deny actions.