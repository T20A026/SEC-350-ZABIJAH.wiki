# Chosen Group: APT 22
**Other Names:** Suckfly, Wet Panda, G0039, BRONZE OLIVE, Group 46,  or Barista

The threat group chosen for this project is APT22. This APT is a well known Chinese based group known for using web shell scripts, and stolen certificate based malware to attack many different industries including, but not limited to; Healthcare, Industrial, Transport, Research, and military. From most of their known attacks they seem more focused on creating backdoors in networks, and stealing assets more so than causing damage to the network directly. There are a few articles out there from some major healthcare companies in India which have had cancer research stolen by APT 22. 

APT22 not only uses Malware to steal this data, but they also steal certificates in a fashion much like the older APT “Blackfly” did and similar practices are used by APT “Greyfly”; Both of which are thought to share  group members with APT 22, “Suckfly”. We plan to harden a network to protect  these vectors, against attack methods used by APT22. Methods we intend to implement include logging focused on Certificates  and access to them, and employing strong Intrusion prevention presence and web security to prevent reverse shells, and XSS. 

Example of APT22 Attack Lifecycle(AKA, What we will be preventing):

- Identify a target:

  - Previous attacks have shown that APT22 targets organizations and groups with open source/public information

- Leverage a known vulnerability

  - In a past attack, APT22 leveraged a vulnerability on Windows and installed the Nidiran backdoor on target systems.

- Gain access to the internal network and move laterally

- Expand the foothold

  - APT22 has been known to scan a network for open and unsecured ports on the target network to expand a foothold

- Exfiltrate information from the target network onto APT22s own infrastructure through means such as the implemented back door.

## Overview of TTPs Used by APT22
Below are TTPs used by APT22 and how we attempted to replicate them:
- Identify a target(APT22 targets open source targets)
  - We are the attacker and target in this project. An nmap scan would expose our systems as targets to a threat actor. They would see ports 80 and 21 open on the server.
- Leverage a known vulnerability
  - The Misconfigured Alias vulnerability is known and that is what we used in this project.
- Move laterally
  - We attempted lateral movement, but due to one of our systems completely breaking, we were unable to do so
- Expand the Foothold
  - We uploaded a backdoor file to the target systems by utilizing a folder permissions vulnerability on the FTP server, just like APT22 would, in order to expand our foothold.
- Exfiltrate information from the target network
  - Through directory traversal on the website, we were able to exfiltrate data off of the web server, such as a wireguard configuration file.

## Resources:

Mandiant APT Article:
https://www.mandiant.com/resources/insights/apt-groups

AHA APT Powerpoint:
https://www.aha.org/system/files/media/file/2020/11/hc3-threat-briefing-tlp-white-chinese-state-sponsored-cyber-activity-november-19-2020.pdf 

APT Spreadsheet:
https://docs.google.com/spreadsheets/d/1H9_xaxQHpWaa4O_Son4Gx0YOIzlcBWMsdvePFX68EKU/edit#gid=361554658

Mitre ATT&CK Entry:
https://attack.mitre.org/groups/G0039/

APT22 Article List:
https://malpedia.caad.fkie.fraunhofer.de/actor/apt22
