# November 12, 2021
### Powershell
* Bash has commands and PS has cmdlets 
* PS cmdlet Syntax = Verb-Noun, like Update-Help and Get-Help | more
* To list every cmdlet: get-command
* Used to automate many aspects of domain administration and course delivery on cyber.local

# November 5, 2021
### What is Bash
* Linux based, open source
* Part of Bourne Again SHell
* Analogous to Windows CDM
* A Command Line Interpreter (CLI) that is meant to implement the POSIX standard
* Written in 1989 to replace Bourne shell, which was created in 1976
* Default shell for most nix OS, though there are others like ksh, zsh, csh, etc.

# September 29, 2021
### Linux File Permissions
* Create new user by using the command _useradd (name)_
* Use _groupadd (group name)_ to add a group
* The command _usermod -aG (group) (name)_ adds a user to a group
* Use _mkdir /(dir name)_ to make a directory
* You can use _su - (name)_ to switch users

# September 28, 2021
### Securing SSH from remote root access
* Login to main user (kel) on dhcp01 and go into _sudo -i_
* Once in sudo, enter _vi /etc/ssh/sshd_config_. This opens a text editor for the sshd configuration
* Go into editing mode and find the line that says _PermitRootLogin_. Switch the _yes_ at the end to _no_. If there is a # at the beginning, remote it (# means it is commented)
* Save the file and restart using _service sshd restart_
* I created a back up user before doing all of this just in case I messed something up
* After this was successful, I logged back in and reverted the text file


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
