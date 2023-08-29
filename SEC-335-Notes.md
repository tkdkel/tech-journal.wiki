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