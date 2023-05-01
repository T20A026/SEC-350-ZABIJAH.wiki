This page will explain the contributions that each team member made to the project.

# Zachary Morris
## APT and TTP Research
- Zachary helped with the research portion of this project by identifying an APT group to attempt to replicate the TTPs of and then researching the APT group to identify their attack methods and TTPs.
## Nginx Web Server Configuration
### Server and Website Setup
- Zachary created the directory structure of the nginx web server website. 
- He also added a website to the server.
  - Note: Base code for the website was provided by ChatGPT
### Path Traversal and PHP Setup
- Zachary also researched and configured the misconfigured nginx aliasing used in this project to create a directory traversal vulnerability
- Zachary also provided the backdoor.php file used as the backdoor in this lab.
  - Note: The backdoor.php file came from a previous class(Ethical Hacking and Penetration Testing). The source file can be found [here](https://github.com/tennc/webshell/blob/master/fuzzdb-webshell/php/simple-backdoor.php)

## Worked on Wazuh Configuration
- Zachary helped troubleshoot Wazuh configuration issues in the lab.
- Zachary implemented various configurations for Wazuh to attempt to gather Windows folder access logs, but was unsuccessful
- Together, Zachary and Abijah worked 10+ hours to attempt to configure Wazuh for folder access logging.

## Troubleshooting RDP Connections
- Zachary attempted to fix issues surrounding RDP to wks01.
  - He changed various configurations, proofread firewalls, and changed different permission, but there was no success.
  - Zach and Abijah troubleshot this for 8+ hours, with no success.

## Planning and Methodology
- Zachary and Abijah discussed the approaches they would take to the project, including attack vectors and vulnerability exploitation as well as logging and detection.

## Documentation 
- Zachary and Abijah both wrote up documentation together.

***

# Abijah Buttendorf
## FTP Server Configuration
- Installed vsftp
  - Created FTP user
  - Configured default ftp root directory
  - Configured anonymous ftp access
  - Configured Vulnerable Folders
## 
- Configured Windows Folder Auditing
  - Configured GPO
  - Changed Folder Permissions
  - Folder Audit Policies
  - Broke windows AD Connection to wks1
## Worked on Wazuh Configuration
  - Configured Windows Logging
  - Configured Windows Event Subscriptions
  - Windows Firewall Config
  - Researched alternatives 
## Attack vector planning

