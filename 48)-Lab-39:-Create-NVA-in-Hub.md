# Create NVA in Hub

## Enable IP forwarding in Huv-Server
1.Click on Virtual Machines. 
2. Click on VM which need to be act as NVA(here Hub-Server). Click on Networking. Click on Network settings. 

<img width="1797" height="848" alt="image" src="https://github.com/user-attachments/assets/11fcfe76-a71d-40cc-9ec3-291552967ef0" />

<img width="1896" height="868" alt="image" src="https://github.com/user-attachments/assets/585993d7-7943-4369-912c-dbce649f9004" />

3. Click on Network interface. 

<img width="1919" height="873" alt="image" src="https://github.com/user-attachments/assets/ff97787c-e6c5-4c5d-9156-b13f97054d4c" />

4. Click on IP configurations.

<img width="1530" height="872" alt="image" src="https://github.com/user-attachments/assets/e22d5706-bed8-4425-b8eb-d3690b09e862" />

5. Click on Enable IP forwarding. Click on Apply.

<img width="1549" height="872" alt="image" src="https://github.com/user-attachments/assets/f0535eba-1b40-4c3d-8619-2754ec9c25af" />

## Configure the Hub-Server as NVA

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
