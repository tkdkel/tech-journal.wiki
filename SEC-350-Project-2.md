# Remote Access Research and Integration - Wireguard
## Initial Setup
* First I had to create a firewall rule to allow Jump to access the internet. I did this using:
```
configure
set firewall rule DMZ-to-WAN rule 999 action accept
set firewall rule DMZ-to-WAN rule 999 source address 172.16.50.4
```
* Next I had to install Wireguard on the Jump box using:
```
sudo apt update
sudo apt install wireguard
```
* Once Wireguard was installed, I had to create keys for the client and server. I did this using the command:
```
wg keygen | tee sprivatekey | wg pubkey > spublickey
wg keygen | tee cprivatekey | wg pubkey > cpublickey
```
> In this command the 's' stands for server and the 'c' stands for client

## Wireguard Config
* Wireguard needs to have a config file in order to function. To set this up I used the command:
```
sudo nano /etc/wireguard/wg0.conf
```
* The config file had to be set up in a certain way. The screenshot below shows how I set it up. I used [this](https://wiki.archlinux.org/title/WireGuard) documentation and [this](https://www.digitalocean.com/community/tutorials/how-to-set-up-wireguard-on-ubuntu-20-04) documentation as references.
![image](https://user-images.githubusercontent.com/71239751/230412587-a663053d-486e-47b3-a2d1-72d6b6e833f8.png)
> Never show your private key :)
* In order to allow IP forwarding I had to edit ```/etc/sysctl.conf```. I uncommented the line ```#net.ipv4.ip_forward=1``` and checked that this worked with the command:
```
sudo sysctl -p
```
* The listening ports also had to be allowed through. I was able to do this with:
```
sudo ufw allow 51820/udp
sudo ufw allow OpenSSH
```
> Restart with ```sudo ufw disable``` and ```sudo ufw enable```

## Firewall Config and Startup
* Traveller and Jump had to be able to communicate, which means that edge01 needed a new WAN-to-DMZ firewall rule:
```
set firewall name WAN-to-DMZ rule 30 action accept
set firewall name WAN-to-DMZ rule 30 description “VPN to Jump”
set firewall name WAN-to-DMZ rule 30 destination address 172.16.50.4
set firewall name WAN-to-DMZ rule 30 destination port 51820
set firewall name WAN-to-DMZ rule 30 protocol udp
commit
save
```
* A NAT destination rule also had to be added:
```
set nat destination rule 30 description "Allow port access"
set nat destination rule 30 destination port 50120
set nat destination rule 30 inbound-interface eth0
set nat destination rule 30 protocol udp
set nat destination rule 30 translation address 172.16.50.4
set nat destination rule 30 translation port 51820
commit
save
```


## Issues I Faced
* I spent about 20 minutes trying to figure out why Jump couldn't connect to the internet before realizing I didn't have a rule set up to do that...
* Wireguard's command to generate a key is ```genkey```, _NOT_ ```keygen```.
* It took me a while to understand the IP tables. I looked through a lot of this [unnoficial Wireguard GitHub](https://github.com/pirate/wireguard-docs) to understand it better. 