# Threat Actor - Fox Kitten
[Fox Kitten](https://attack.mitre.org/groups/G0117/) is a state-sponsored threat actor that is believed to operate out of Iran. The group has been active since at least 2014 and has been linked to numerous cyber espionage campaigns against various targets, including governments, military organizations, and academic institutions.

The group's motivation is believed to be political and economic espionage, as well as the theft of sensitive information that could be used to further Iran's geopolitical goals. Fox Kitten has been linked to a number of high-profile incidents, including attacks on the Israeli energy sector and the U.S. aerospace industry.

In terms of TTPs, Fox Kitten is known for using a variety of techniques to gain access to their targets' networks and steal sensitive information. These include, but are not limited to:
* Spear-phishing emails: Fox Kitten has been known to use highly customized spear-phishing emails to deliver malware to their targets. These emails often appear to be from trusted sources and contain malicious attachments or links.
* Watering hole attacks: The group has also been known to compromise legitimate websites that are frequently visited by their targets, and use them as a means of delivering malware.
* Exploit kits: Fox Kitten has used exploit kits to deliver malware and gain access to their targets' networks. They have been known to use the publicly available exploit kit, Metasploit, as well as their own custom-built kits.
* Custom malware: Fox Kitten has been known to develop their own custom malware, including backdoors and remote access trojans (RATs), which are designed to evade detection and provide the attackers with persistent access to their targets' networks.
* Social engineering: The group often employs social engineering techniques to trick their targets into clicking on malicious links or downloading malware.

One specific incident attributed to Fox Kitten occurred in 2019, when the group was linked to a series of attacks on several major U.S. government agencies, including the Department of Labor and the Federal Energy Regulatory Commission. The attacks were believed to be part of a larger campaign aimed at stealing sensitive government data and intellectual property.

In these attacks, Fox Kitten reportedly used a combination of spear-phishing emails and watering hole attacks to gain initial access to their targets' networks. They then deployed custom malware designed to evade detection and establish persistent access to the compromised systems.

# Configuration
## Wazuh server
We used our pre-configured Wazuh server as our detection method. Not much had to be changed on this system, aside from the rules configuration. All setup documentation for the Wazuh/OSSEC agent can be found [here](https://github.com/tkdkel/tech-journal/wiki/SEC-350#wazuh). Since this was already set up, we just had to focus on changing the ruleset located under ```var/ossec/etc/rules/local_rules.xml```. While these rules are usually default in the MITRE dashboard, they wouldn't trigger sometimes so we manually added custom rules to help with that. We set the rules up to detect four of the attack methods that Fox Kitten uses: Brute forcing RPD credentials, valid credentials, adding and changing users, and lateral movement via SSH. The rulesets were configured using the MITRE ATT&CK dashboard on Wazuh, so they had to include [technique IDs](https://attack.mitre.org/techniques/enterprise/). 

### Brute Force Ruleset

![image](https://user-images.githubusercontent.com/71239751/236044024-438cf1da-8d93-4f5e-9fc8-98fc2d453a59.png)

This rule is under the group names sshd, local, and syslog. The MITRE ID for brute force is [T1110](https://attack.mitre.org/techniques/T1110/). The following rule was configured under ```var/ossec/etc/rules/local_rules.xml```:
```
<group name="local,syslog,sshd,">

  <rule id="100001" level="5">
    <if_sid>5716</if_sid>
    <srcip>1.1.1.1</srcip>
    <description>sshd: authentication failed from IP 1.1.1.1.</description>
    <group>authentication_failed,pci_dss_10.2.4,pci_dss_10.2.5,</group>
  </rule>

  <rule id="100002" level="10" frequency="8" timeframe="120" ignore="60">
    <if_matched_sid>100001</if_matched_sid>
    <description>sshd: brute force trying to get access to the system.</description>
    <same_srcip />
    <mitre>
      <id>T1110</id>
    </mitre>
  </rule>

</group>
```

### Adding Users Ruleset

![image](https://user-images.githubusercontent.com/71239751/236047168-69f7f27e-f6f3-4dbc-b348-83b5838a3727.png)

This rule is under the group names syslog and adduser. The MITRE ID for adding a user is [T1136](https://attack.mitre.org/techniques/T1136/). The following rule was configured under ```var/ossec/etc/rules/local_rules.xml```:
```
<group name="syslog,adduser,"> 
  <rule id="5902" level="8">
    <match>^new user|^new account added</match>
    <description>New user added to the system.</description>
    <mitre>
      <id>T1136</id>
    </mitre>
    <group>pci_dss_10.2.7,pci_dss_10.2.5,pci_dss_8.1.2,gpg13_4.13,gdpr_IV_35.7.d,gdpr_IV_32.2,hipaa_164.312.b,hipaa_164.312.a.2.I,hipaa_164.312.a.2.II,
           nist_800_53_AU.14,nist_800_53_AC.7,nist_800_53_AC.2,nist_800_53_IA.4,tsc_CC6.8,tsc_CC7.2,tsc_CC7.3,</group>
 </rule>
</group>
```

### Valid Accounts Ruleset

![image](https://user-images.githubusercontent.com/71239751/236053144-ad6124c9-8eac-4830-9a3b-5c0cfbb69647.png)

This rule is under the group name windows. The MITRE ID for valid accounts is [T1078](https://attack.mitre.org/techniques/T1078/). The following rule was configured under ```var/ossec/etc/rules/local_rules.xml```:
```
<group name="windows,">
 <rule id="64102" level="3">
    <if_sid>64100</if_sid>
    <field name="win.system.eventID">^20158$</field>
    <description>Remote access login success</description>
    <options>no_full_log</options>
    <mitre>
      <id>T1078</id>
    </mitre>
    <group>authentication_success,pci_dss_10.2.5,pci_dss_8.1.5,gpg13_7.1,gpg13_7.2,gdpr_IV_35.7.d,gdpr_IV_32.2,hipaa_164.312.b,hipaa_164.312.a.1,
    nist_800_53_AU.14,nist_800_53_AC.7,nist_800_53_AC.2,tsc_CC6.8,tsc_CC7.2,tsc_CC7.3,tsc_CC6.1,</group>
  </rule>
</group>
```

### Lateral Movement via SSH Ruleset

![image](https://user-images.githubusercontent.com/71239751/236057719-6fec655c-b769-4bcf-a624-7e59965a53df.png)

This rule is under the group names sshd and syslog. The MITRE ID for remote services is [T1021](https://attack.mitre.org/techniques/T1021/). The following rule was configured under ```var/ossec/etc/rules/local_rules.xml```:
```
<group name="sshd,syslog,"> 
  <rule id="5715" level="3">
    <if_sid>5700</if_sid>
    <match>^Accepted|authenticated.$</match>
    <description>sshd: authentication success.</description>
    <mitre>
      <id>T1078</id>
      <id>T1021</id>
    </mitre>
    <group>authentication_success,pci_dss_10.2.5,gpg13_7.1,gpg13_7.2,gdpr_IV_32.2,hipaa_164.312.b,nist_800_53_AU.14,nist_800_53_AC.7,
    tsc_CC6.8,tsc_CC7.2,tsc_CC7.3,</group>
  </rule>
</group>
```

## MGMT01
Mgmt01 was used to manage the Wazuh dashboard and monitor the alerts coming from mgmt02. We were able to invoke the attacks by using ssh and the remote desktop from traveler to mgmt02. These are examples of the alerts that showed up:

### Brute Force

![image](https://user-images.githubusercontent.com/71239751/236062504-721e37c5-dcff-4f27-87dc-d5fd5452ada2.png)

### Valid Accounts

![image](https://user-images.githubusercontent.com/71239751/236062889-4d2117bf-d29f-4aa5-8d1a-50bc79d11565.png)

### User Account Created

![image](https://user-images.githubusercontent.com/71239751/236077970-ccadb9af-cd6e-4f22-af0d-53ba0c215922.png)

# Invoking Attacks
We used mgmt02 to simulate attacks that Fox Kitten would use. We struggled to get the exact MITRE IDs but did manage to get the alerts to show up. To get the brute force alert as well as lateral movement, we SSH'd from traveler to mgmt02 and used Remote Desktop Connection to connect. The brute force specifically required multiple password attempts being incorrect, then having one that was correct. In order to get the alert for valid accounts, all we had to do was log in correctly.

# Sources
[MITRE Enterprise Techniques ](https://attack.mitre.org/techniques/enterprise/)

[MITRE Fox Kitten](https://attack.mitre.org/groups/G0117/)

[Wazuh Rules Syntax](https://documentation.wazuh.com/current/user-manual/ruleset/ruleset-xml-syntax/rules.html)

[Wazuh GitHub Ruleset List](https://github.com/wazuh/wazuh/tree/master/ruleset/rules)

[Wazuh Custom Rules and Decoders](https://documentation.wazuh.com/current/user-manual/ruleset/custom.html)

[Enhancing Wazuh with MITRE](https://documentation.wazuh.com/current/user-manual/ruleset/mitre.html)

[Wazuh Agent Enrollment](https://documentation.wazuh.com/current/user-manual/agent-enrollment/index.html)

# Work Split
### Mark
* Wazuh setup
* Netcat setup
* Agent deployment
* Lots of troubleshooting

### Kel
* Custom rule setup
* Documentation
* Invoking alerts
* Agent monitoring setup
