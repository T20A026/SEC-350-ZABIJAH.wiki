## Wazuh folder access logging with windows

This is an (Incomplete) guide to logging folder access using Wazuh agents, and windows GPO


***

### Enable Auditing:

First open your windows GPO Editor on the target system:

Navigate to /Local Computer Policy/Computer Configuration/Windows Settings/Security Settings/Local Policies/Audit Policy

From that pane select "Audit object access" and enable both Success and Failure

Now go to the folder you want to log

Right Click, go to properties, Then select Security Tab, then Advanced

Then Select the Auditing Tab, and click continue

Then add a new entry with the following Settings:

Principal: Users

Select the Permissions, to audit log

Example of Audit policy location, and configuration:

![image](https://user-images.githubusercontent.com/70958837/235376286-784cbd78-78c9-4ea2-a569-234978f0ed85.png)


Then click OK, Apply, OK, and exit the window.

***

### Testing Windows Logs

Now to check that out policy is working:

Open the folder we are logging a few times

Open windows Event Viewer

Navigate to /Event Viewer/Windows Logs/Security

Now click "Filter Current Log" on the right

Select the "Information" checkbox and set the ID to 4663, the windows folder audit ID

You should now see a few events in the viewer with the 4664 ID

If you click on them you should see an entry like this:

![image](https://user-images.githubusercontent.com/70958837/235376300-73ce390d-4ac2-472d-a3aa-cabd84175ebd.png)

This Shows the user, and the Folder that was accessed.


***


### Wazuh Logging 

Here we will be configuring Wazuh to store and display these windows event logs.


## IMPORTANT
Unfortunately we ran into various issues when trying to log Windows folder access on Wazuh. We suspect it may have had something to with when we unjoined WKS01 from the domain. We think this broke WKS01 and we spent roughly 10 hours trying to fix the issue to no avail.



