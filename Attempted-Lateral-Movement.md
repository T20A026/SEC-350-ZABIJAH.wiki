# Possible Lateral Movements

##  SSH access to WKS1

- The attacker now has access to an unprivileged user account on the target system
- With this the attacker could use this role, to check for file system changes, see installed applications, and possibly deploy living off the land tactics

## FTP and Backdoor access to NGINX
- Additionally the Attacker has access to the Uploads folder, and unless this is patched access to any of the files placed there, and in the html folder for downloads.
- They also have access to the box, with the nginx user via a backdoor, which would be a starting point for root elevation, and a possible compromise, which with an admin this lazy is likely. 

## Goals
- With these access points, the attacker's could easily continue with their goals, and take opportunities to capture sensitive data, and more network compromise. Although APT22 never destroyed data, they are happy to take it as their own. 