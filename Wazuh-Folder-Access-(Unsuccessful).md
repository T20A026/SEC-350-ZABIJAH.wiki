


***


### Wazuh Logging 

Here we will be configuring Wazuh to store and display these windows event logs.


## IMPORTANT
Unfortunately we ran into various issues when trying to log Windows folder access on Wazuh. We suspect it may have had something to with when we unjoined WKS01 from the domain. We think this broke WKS01 and we spent roughly 10 hours trying to fix the issue to no avail.

We tried many approaches from the standard guides to scrape the windows Security log, to as far as creating log forwarding subscriptions to read, these all yielded no results. Additionally we spoke with a few others about the issue, and we where unable to come to the bottom of it. Even ChatGPT had no fix!


