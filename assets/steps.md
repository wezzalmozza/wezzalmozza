<img width="452" height="680" alt="image" src="https://github.com/user-attachments/assets/f2f37350-3130-4985-93ac-933495d47276" />

we will start with this part of the topology
Register Kali in GNS3
1. Make sure Kali is powered off in VMware Workstation.
2. Open GNS3.
3. Go to Edit → Preferences.
4. Select VMware VMs.
5. Click New.
<img width="1095" height="807" alt="image" src="https://github.com/user-attachments/assets/21f5d8ed-5bb0-4b93-ab91-8569ffdecba8" />
then you will find the kali linux machine in the endpoints add it to the topology
<img width="645" height="350" alt="image" src="https://github.com/user-attachments/assets/1f30630e-1f1e-4f81-a503-0342cbf46543" />
made this topology and started them now let's configure what needed
let's find our ip address of the kali and also configura our gateway
<img width="615" height="133" alt="image" src="https://github.com/user-attachments/assets/9afa0999-4ae5-4ea7-be33-52ae2be75639" />
configure the gateway
sudo ip route replace default via 172.16.50.254
Configure R-EXT
Start your router in GNS3.

Open its console.
~~~
enable
configure terminal

hostname R-EXT

interface FastEthernet0/0
 description TO-SW-EXTERNAL
 ip address 172.16.50.254 255.255.255.0
 no shutdown
 exit

interface FastEthernet0/1
 description TO-PFSENSE-WAN
 ip address 172.16.60.1 255.255.255.252
 no shutdown
 exit
~~~
Configure static routes
These routes will allow R-EXT to forward traffic toward internal networks behind pfSense.
~~~
ip route 192.168.0.0 255.255.0.0 172.16.60.2
ip route 10.10.0.0 255.255.0.0 172.16.60.2
end
write memory
~~~
Verify R-EXT
~~~
show ip interface brief
~~~
<img width="828" height="125" alt="image" src="https://github.com/user-attachments/assets/9415cc4b-92f8-4cf7-bae5-7c5c7ba52e0a" />
link the eth2 which is the mvnet 3 in the cloud with the switch 
then ping the kali machine 

ping 172.16.50.10

 


