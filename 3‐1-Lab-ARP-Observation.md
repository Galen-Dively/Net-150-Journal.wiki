### What I learned
We learned how to clear arp cache and how MAC addresses relate to arp.

### Issues
I was not able to clear the arp cache as I do not have administrative privileges but I used my neighbors ip address to ping instead. For deliverable six I was unable to get an arp packet as I cannot clear my cache.


### Question

Do dump your arp cache in linux you can use the ip command. Using "ip -s -s neigh flush all" will clear your ARP cache. For specific ARP entries you can use the arp command, arp -d <ip address>.