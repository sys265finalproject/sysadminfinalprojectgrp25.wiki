# Milestone 1 Notes, Troubleshooting, and Build Doc

## FW (Pfsense):
 - We decided to use a /28 subnet mask because it only allows 14 usable hosts on the network and we only have roughly 10 devices which allows us to keep things simple while limiting the number of addresses that could be used by bad actors in a production environment. 
 - Once the LAN had been defined, we performed initial config through the pfsense GUI on a networked wks1
 - We outlined the ip schema we would use for our network in a google sheets form, and plan to set static addresses until we get both of our DHCP servers up where we will make MAC address reservations
### Requirements Verification (RVTM):
 - We will be including screenshots of successful pings to WAN ip addresses like champlain.edu and google.com once each workstation & piece of infrastructure is networked
## DC1 (Windows Server Core 2019): 
 - Once networked to the static IP we had defined on our sheet, we installed Active Directory Domain Services and installed a new forest named "sysadmin.local" with the following commands:\
`Install-WindowsFeature AD-Domain-Services -IncludeManagementTools`\
`Install-ADDSForest -DomainName sysadmin.local`
 - We also turned off automatic windows updates, which aren't necessary for this project environment, but in a production environment would be a grave mistake allowing adversaries to exploit unpatched vulnerabilities. 
### Requirements Verification (RVTM):
 - In order to demonstrate our redundant ADDC we will be simulating a crash/malfunction where DC1 goes  
 down, and then attempt to login to WKS1/2 using a named domain account perform "whoami"   
     
## DC2 (Windows Server Core 2019)    
 - We set static ip according to our ip network sheet, and set the DNS to DC1's ip address.   
 - This allows DC2 to join the domain of sysadmin.local before we setup any DNS server   
 - If you do not set the DNS server to the existing domain controller's IP address, you will not be  successful in joining the domain!   
 - We also removed automatic updates for this server, same as DC1   

## MGMT1 (Windows Server Desktop 2019)
 - After setting the proper static IP address and DNS server, we joined to our sysadmin.local domain.   
 - We then added both DC1 and DC2 to our existing servers by searching in active directory for them. 
 - We installed ADDS on DC2, allowing for redundancy incase DC1 should fail, and created both a named (non-privileged) user account as well as a named domain administrator account to test logins.     
### Requirements Verification (RVTM):     
 - We will include screenshots of connected servers as well as computers (WKS1/WKS2) and users that are on our domain of sysadmin.local      
   
## WKS1 & WKS2 (Windows 10 Desktop)
 - WKS had already been networked because of us configuring the pfsense GUI earlier, so all we needed to do was add a primary and secondary DNS server. 
 - For our primary we had to use 192.168.1.3 (ip address of DC1) in order to join our domain, for our secondary we chose 8.8.8.8, which we will fall back on for WAN routing given that DNS on DC1 & DC2 has not be configured yet.  
 - We turned off the existing firewall rules that were preventing ICMP (ping) requests from our other infrastructure servers so that we could effectively test connections between these devices. 
### Requirements Verification (RVTM):  
 - We have included screenshots showing both w1-sys265 and w2-sys265 being joined to sysadmin.local    
 - We have also included screenshots of pinging domains outside our LAN such as google.com and champlain.edu
