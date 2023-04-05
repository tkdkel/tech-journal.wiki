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
* The config file had to be set up in a certain way. The screenshot below shows how I set it up. I used [this](https://wiki.archlinux.org/title/WireGuard) documentation as a reference.


## Issues I faced
* I spent about 20 minutes trying to figure out why Jump couldn't connect to the internet before realizing I didn't have a rule set up to do that...
* Wireguard's command to generate a key is ```genkey```, _NOT_ ```keygen```.