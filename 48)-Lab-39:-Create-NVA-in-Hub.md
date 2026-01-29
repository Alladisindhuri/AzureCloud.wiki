# Create NVA in Hub

1. Create a VM in Hub.
2. Open Putty and login with the Public Ip.

<img width="1058" height="927" alt="image" src="https://github.com/user-attachments/assets/fbab5dbf-1e48-4711-940e-c8aab5f1fcae" />

3. Run command to enable ip forwarding:  sudo sysctl -w net.ipv4.ip_forward=1

<img width="1297" height="1005" alt="image" src="https://github.com/user-attachments/assets/3184815e-c5e4-4c04-9698-1c45cac2a371" />

4. To copy the above command into a system file. next time we run the server it will automatically run the ip forwarding command.

Command: echo "net.ipv4.ip_forward = 1" | sudo tee -a /etc/sysctl.conf

<img width="1504" height="1010" alt="image" src="https://github.com/user-attachments/assets/84547113-e2ea-4574-a794-e0221c33ee2b" />

5. Verify if it is enabled

<img width="1463" height="1003" alt="image" src="https://github.com/user-attachments/assets/a77829ea-99c7-497b-a254-5538faf704f1" />


Configure iptables on Hub-VM:

6. Command:  

sudo iptables -A FORWARD -s 172.17.0.0/24 -d 172.18.0.0/24 -j ACCEPT
sudo iptables -A FORWARD -s 172.18.0.0/24 -d 172.17.0.0/24 -j ACCEPT    (for accepting reverse traffic)

<img width="1517" height="1007" alt="image" src="https://github.com/user-attachments/assets/28e9bef2-3d6a-420c-8c47-88c1e8d5a636" />

7. To establish the connection

Command: sudo iptables -A FORWARD -m state --state ESTABLISHED,RELATED -j ACCEPT

<img width="1605" height="1016" alt="image" src="https://github.com/user-attachments/assets/afad9314-96ac-4128-b01c-213b2e946d79" />

8. First we have to update the package list.( updates the system packages to latest update)

Command: sudo apt-get update

<img width="1694" height="999" alt="image" src="https://github.com/user-attachments/assets/48c51831-16d8-44f3-a009-781becf450b9" />

9. Install iptables-persistent to save rules:
sudo apt-get install iptables-persistent -y

When prompted during installation:

"Save current IPv4 rules?" → Select Yes (press Tab to highlight Yes, then Enter)
"Save current IPv6 rules?" → Select Yes

<img width="1888" height="939" alt="image" src="https://github.com/user-attachments/assets/b064a8ca-e23d-48bf-ae9c-3d1e071e70cf" />

<img width="1902" height="1019" alt="image" src="https://github.com/user-attachments/assets/af246441-72e5-4048-8edf-b397aa6408af" />

<img width="1344" height="1017" alt="image" src="https://github.com/user-attachments/assets/e28f5343-464b-4a2f-8f18-86a4f3fb5f01" />

10. Save the iptables rules:
sudo netfilter-persistent save

<img width="1360" height="997" alt="image" src="https://github.com/user-attachments/assets/6f47bf2b-86d1-4ec6-a08a-a14327bd4585" />


### Create Route Tables

Hub Vnet route Table for public subnet:

<img width="1910" height="862" alt="image" src="https://github.com/user-attachments/assets/c9ae4788-6a0b-4753-886e-3ee9f0933eaf" />

Effective routes of Hub:
1. Go to VM, settings -> Networking -> Click on Network interface. 

2. In network interface menu, Help -> Effective routes.

<img width="1906" height="952" alt="image" src="https://github.com/user-attachments/assets/d11c9c9d-a814-4569-8109-134385b5d5fa" />

Flip_App Subnet: It has no custom route table.( It uses only system routes)

<img width="1918" height="861" alt="image" src="https://github.com/user-attachments/assets/10af767d-bfe1-4f30-91b6-394d40572066" />

Skillup_App subnet: It has no custom route table.( It uses only system routes)

<img width="1913" height="865" alt="image" src="https://github.com/user-attachments/assets/01171867-c425-4f66-a565-fed1de7c08ed" />

Now Create route tables for Flip_app and Skillup_app:



