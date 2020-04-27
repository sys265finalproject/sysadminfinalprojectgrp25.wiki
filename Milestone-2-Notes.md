# Milestone 2 Project Notes:

##  MGMT2 (Ubuntu 18.04 LTS)
### Initial Networking and Domain Join
 - We first need to change the ip to a static address through netplan (indents are missing, but _can only be done with spaces_, not indents!:\
`network:`\
`ethernets:`\
`ens160:`\
`dhcp4: no`\
`addresses: [192.168.1.10/28]`\
`gateway4: 192.168.1.1`\
`nameservers:`\
`addresses: [192.168.1.3, 8.8.8.8]`\
`version: 2`
 - Once we have network connection, we will grab the latest packages, and then install realm to be able to join our existing sysadmin.local domain:\
`sudo apt update`\
`sudo apt -y install realmd libnss-sss libpam-sss sssd sssd-tools adcli samba-common-bin oddjob oddjob-mkhomedir packagekit`
 - We then have to install resolvconf in order to permanently set our DNS server, do that with the following commands shown below:\
`sudo apt install resolvconf`
 - We can then configure resolvconf to add our primary and secondary name servers by adding the following lines to /etc/resolvconf/resolv.conf.d/head:\
 `nameserver 192.168.1.3`\
  `nameserver 192.168.1.4`\
`nameserver 8.8.8.8`\
`search sysadmin.local`
 - Following a quick restart of a couple services we should be ready to ping our other servers/workstations by their FQDN:\
`systemctl enable resolvconf`\
`systemctl restart systemd-resolved`\
 `systemctl restart resolvconf`\

### RVTM: 
 - We should now be able to ping other workstations/servers on our domain, as well as external addresses\
 `ping <example dns entry>.yourdomain.local`\
` ping champlain.edu`\
`ping google.com`

### Installation and Configuration of Ansible (for later reference, I used [this guide](https://argonsys.com/microsoft-cloud/articles/configuring-ansible-manage-windows-servers-step-step/))
 - We will first start by adding the ansible repository to our mgmt2 server:\
`sudo apt-add-repository ppa:ansible/ansible`\
`sudo apt-get update`\
`sudo apt-get install sshpass ansible -y`\
`sudo apt-get install python-pip python-setuptools -y`\
`sudo pip install wheel pywinrm pywinrm[kerberos]`
 - Double check ansible has installed correctly by issuing the following command:\
`ansible --version`
 - As root, create/edit the existing file in /etc/sudoers.d to reflect the following:\
 `<ansible username>          ALL=(ALL)        NOPASSWD: ALL`
 - This allows our ansible user to elevate to root without using a password. 
### Configuration of Kerberos allowing us to access Domain infrastructure from MGMT2
 - Edit /etc/krb5.conf and insert the following to the existing configuration:

`[realms]`\
`<DOMAINNAME>.LOCAL = {`\
  `kdc = <hostname>.<DOMAINNAME>.LOCAL`\
`}`

`[domain_realm]`\
`.<DOMAINNAME>.local = <DOMAINNAME>.LOCAL`\
`<DOMAINNAME>.local = <DOMAINNAME>.LOCAL`\

- We can test our kerberos configuration with the following:
 
`kinit <username of domain admin>@<DOMAIN NAME>.LOCAL`\
- We can see the current Kerberos Keyring Record by issuing the `klist` command as well. 

- Now we need to update the kerberos inventory file with our windows servers by editing /etc/ansible/hosts to look like below:\
`[windows]`\
<dns name of server>.<domainname>.local\
 - We added both DC1, DC2, and MGMT to this list, but if you only have one management server only add that. 
 - The name [windows] is simply the name of the group, and can be named anything but it needs to relate to where the credentials are stored, which is what we will do now:
 - Create the following directory and file (/etc/ansible/group_vars/windows) to store kerberos credentials in for ansible, and add the following to it:
`---`\
`ansible_user: <domain admin username>`\
`ansible_password: <strong-password>`\
`ansible_port: 5986`\
`ansible_connection: winrm`\
`ansible_winrm_server_cert_validation: ignore`\
 
### RVTM:
- We can then test our credentials/configuration with the following:\
`ansible windows -m win_ping`

##  util (CentOS7)
### Initial Networking and Domain Join
 - We first need to change the ip to a static address using nmtui to set the IP:192.168.1.13/28
 - Next we set the DNS using nmtui and add 192.168.1.3 and 192.168.1.4 to the DNS 
 - Now we can install needed packages : \
`yum install sssd realmd oddjob oddjob-mkhomedir adcli samba-common samba-common-tools krb5-workstation openldap-clients policycoreutils-python -y`
 - Now we join the domain using the domain admin account : \
`realm join --user=stevejobs-adm sysadmin.local`

### RVTM:
 - Lastly we run a test to make sure we were added to the domain : \
`realm list`
 - the first line of the output should be the domain

## dhcp1 (CentOS7)
### Initial Networking and Domain Join
 - We first need to change the ip to a static address using nmtui to set the IP:192.168.1.7/28
 - Next we set the DNS using nmtui and add 192.168.1.3 and 192.168.1.4 to the DNS 
 - Now we can install needed packages : \
`yum install sssd realmd oddjob oddjob-mkhomedir adcli samba-common samba-common-tools krb5-workstation openldap-clients policycoreutils-python -y`
 - Now we join the domain using the domain admin account : \
`realm join --user=stevejobs-adm sysadmin.local`
 
### RVTM:
- Lastly we run a test to make sure we were added to the domain : \
`realm list`
 - the first line of the output should be the domain

## dhcp2 (CentOS7)
### Initial Networking and Domain Join
 - We first need to change the ip to a static address using nmtui to set the IP:192.168.1.8/28
 - Next we set the DNS using nmtui and add 192.168.1.3 and 192.168.1.4 to the DNS 
 - Now we can install needed packages : \
`yum install sssd realmd oddjob oddjob-mkhomedir adcli samba-common samba-common-tools krb5-workstation openldap-clients policycoreutils-python -y`
 - Now we join the domain using the domain admin account : \
`realm join --user=stevejobs-adm sysadmin.local`
### RVTM:
- Lastly we run a test to make sure we were added to the domain: \
`realm list`
 - the first line of the output should be the domain
## dhcpd config /etc/dhcp/dhcpd.conf:
### Primary node
 `failover peer "failover partner" { `\
   ` primary; `\
   ` address 192.168.1.7; # $IP of primary node `\
   ` port 519; `\
   ` peer address 192.168.1.8; # $IP of secondary node `\
   ` peer port 520; `\
   ` max-response-delay 60; `\
   ` max-unpacked-updates 10; `\
   ` mclt 3600; `\
   ` split 128; `\
   ` load balance max seconds 3; `\
  `}`
### Secondary node
 `failover peer "failover partner" { `\
   ` secondary; `\
   ` address 192.168.1.8; # $IP of secondary node `\
   ` port 520; `\
   ` peer address 192.168.1.7; # $IP of primary node `\
   ` peer port 519; `\
   ` max-response-delay 60; `\
   ` max-unpacked-updates 10; `\
   ` load balance max seconds 3; `\
  `}`
### DHCP Reservations
 `host dc1-sysadmin { # Hostname `\
 `      hardware ethernet 00:50:56:A1:26:E0; # MAC Address `\
 `      fixed-address 192.168.1.3; # IP Address `\
 `}`

### RVTM:
 - We are able to effectively test DHCP failover by turning off one of our DHCP boxes manually and requesting a new DHCP lease from w1-sysadmin or w2-sysadmin shown below:\
`ipconfig /release`\
`ipconfig /renew`
 - Within a few second a new IP lease should be assigned to the requesting box. 
