# Intro to Ethical Hacking and Passive Recon (8/29)
[Ethical code](https://www.eccouncil.org/code-of-ethics/)
### Types of Security Assessments
* Vulnerability scanning/assessment
  * Identifies potential vulnerabilities
  * Identify and fix potential vulnerabilities
* Penetration testing
  * Identifies and exploits vulnerabilities to verify
  * Identify and fix proven vulnerabilities
  * Not trying to evade detection
* Red teaming
  * Attempts to evade detection
* Adversary emulation
  * Attempts to emulate a specific adversary/threat
### Transparent vs Opaque Box Testing
* Transparent box
  * AKA White Box, Open Box
  * Testers have knowledge of target systems/networks
  * Work with and/or get documentation from system administrators
*Opaque box
  * AKA Black Box, Closed Box
  * Tests have no knowledge of target systems/networks
  * Simulate what an attacker would do
### Phases of Penetration Testing
* Reconnaissance
  * Identify potential targets
  * No interaction with environment yet
* Scanning
  * Scan for live hosts (web applications, databases, etc.)
  * Identify potential vulns (misconfigs, missing patches, password spraying)
* Exploitation
  * Attempt to exploit vulns found in scanning phase
* Reporting
  * Difference between attackers and testers
### Step 1: Reconnaissance
* Active vs passive recon
  * Passive - open-source intelligence (OSINT), publicly available info
  * Active- interacting directly with target (need permission if going beyond public access)
* Goals of recon
  * Network info (IPs, CIDR, domains)
  * Systems (server names, IPs)
  * Web applications
  * Security tools (rirewalls, IDs/IPs, endpoint security)
  * People (leadership, admins, engineers, devs, etc.)
  * Partners (vendors, hosting providers)
### Note on Tools
* Trust
  * We can be somewhat confident of tools listed in kali as well at their tool sources. These are curated by Offensive Security who enjoy a very good reputation
  * We should be very suspicious of compiled binaries and code retrieved from the internet without a good deal of understanding of the tools and tool sources reputation
  * A subset of the tools included with Kali are not the latest or have missing dependencies, we will see examples of this in class
  * Kali is not likely a suitable tool for daily desktop computing, run it in a high powered VM.
* Knowledge
  * Arbitrary running of tools without some level of research into tool options and pitfalls and what is actually occurring on the backend is not a good approach and a recipe for a self inflicted wound
  * Let's focus on manual techniques and the automation can come later 