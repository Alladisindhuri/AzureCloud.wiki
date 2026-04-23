Though NAT Gateway is not present I can see still the packages are downloading.
No NAT Gateway:
<img width="1581" height="841" alt="image" src="https://github.com/user-attachments/assets/38fec5fe-b999-4b19-a59e-f30cc74ee07d" />

Even though there is no NAT gateway, still the server is accessing internet to install services.

Issue 1: In Flip subnet Enable private subnet is not checked. So it May be using the default public Outbound Ip

<img width="1912" height="859" alt="image" src="https://github.com/user-attachments/assets/a5886bd2-4ba3-4826-8399-bdbd6f0e5fd5" />
Then I have enabled the checkbox.
<img width="1915" height="852" alt="image" src="https://github.com/user-attachments/assets/e8db7c4c-a60d-451f-a7ea-eb76cdc046ed" />

Still i can install httpd.

Then i have checked Ip config 

```
curl ifconfig.me
```
Issue 2:
It showed my hub server Ip.

Then i checked if it is forwading IP.

<img width="1392" height="681" alt="image" src="https://github.com/user-attachments/assets/ee815d8e-9c85-4cb2-be9b-9e203ca72c4f" />

Then Checked Flip_NSG rules 
<img width="1897" height="850" alt="image" src="https://github.com/user-attachments/assets/0ed08a48-48c9-4332-af96-3520e8265b05" />

* Somehow the server is accessing the internet, so lets deny internet so completely avoid options to allow traffic
* Then I added a Deny rule at lower priority.

<img width="1895" height="867" alt="image" src="https://github.com/user-attachments/assets/4bc544ae-302a-42d4-a121-032e6d0c3e2b" />

* Now I removed/uninstalled httpd and then again try to install it again.

<img width="1886" height="302" alt="image" src="https://github.com/user-attachments/assets/0aa78005-b189-4901-92fe-43001b9b7544" />

* It failed.

Testing:

Lets uncheck the Enable private Ip checkbox and see if it can access internet now. Since NSG is denying it should not allow it.

No NAT Gateway, but i have unchecked Enable private subnet. So this subnet can access default outbound Ip now.

* Lets again install httpd

<img width="1895" height="544" alt="image" src="https://github.com/user-attachments/assets/8f5cae7d-f708-4441-ae40-bdfdc445c09b" />

Still unable to access it. 
<img width="1893" height="870" alt="image" src="https://github.com/user-attachments/assets/9ef9904e-d4eb-4186-ad12-2d698eec94fb" />


Azure Host finger print issue: created and deletd a vm again created a spoke vm but same private ip. Now this has a different fingerprint and the host saved old VM finger print. issue not allowing to login.

<img width="793" height="513" alt="image" src="https://github.com/user-attachments/assets/eed67f6e-fbcb-4e56-ae6a-567f78258aff" />

<img width="663" height="216" alt="image" src="https://github.com/user-attachments/assets/1e32ae6a-ec3f-4a86-9760-2d9a07a0456e" />

exeucte the command and delete the fingerprint.
```
vi ~/.ssh/known_hosts
```
<img width="1209" height="775" alt="image" src="https://github.com/user-attachments/assets/6cb6d942-d266-42fe-8b37-77d99c9bac96" />

Successfully logged into the VM.

