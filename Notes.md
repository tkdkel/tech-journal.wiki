# September 28, 2021
###Securing SSH from remote root access
* Login to main user (kel) on dhcp01 and go into "sudo -i"
* Once in sudo, enter "vi /etc/ssh/sshd_config". This opens a text editor for the sshd configuration
* Go into editing mode and find the line that says "PermitRootLogin". Switch the "yes" at the end to "no"
> If there is a # at the beginning of the line, remove it (# means it is commented)

# September 24, 2021
### Related to DHCP
* IP address pool
* IP allocation 
* Uses UDP
* Configures logging, static IP, lease time, domain names, and DNSs

# September 10, 2021
### AD- Core Services
* Active Directory Services
* DNS (if DNS is not available, Microsoft will install it during the AD setup Wizard
* DHCP

### DNS- Record Types
* A- Address Record used to resolve a name to an IPv4 address (most common record)
* CNAME- Canonical Name Record used to alias one name to another
* AAAA- Address record used to resolve a name to an IPv6 address
* PTR- Pointer Record used to resolve IPv4 address to a name (inverse query)
* MX- Mail Exchange used to identify the email servers for a domain
* SRV- Service locator used to locate services such as SIP servers, Conference Servers or other services
