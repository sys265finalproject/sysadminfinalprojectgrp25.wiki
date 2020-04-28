# Milestone 3 Notes
## DFS1 & DFS2
### Initial Networking Setup and Configuration + Domain Join
 - Similarly to how I setup DC1 and DC2, I turned off automatic windows updates first. 
 - Rather than setting static ip addresses, I was able to obtain the right IP addresses through DHCP
 - I then joined our domain through sconfig option 1 and renamed the server hostname prior to the restart. 
 - When I tried to add both servers to server manager for installing/configuring DFS services only DFS2 would join, and DFS1 would get a kerberos error (I confirmed that I was logged in as domain admin). 
 - I then troubleshooted by checking DNS records and found that DFS1 had been incorrectly set to the ip address of our DC1. 
 - This caused an IP conflict that took longer than it should have to resolve, but ultimately I fixed the issue by just doing the following on DFS1 through CMD:\
 `ipconfig /registerdns`
 - This forced our DNS server to update it's record for dfs1, effectively solving the issues we were having, even after I had manually changed the DNS record to the correct IP address. 
### Installing DFS Services on DFS1 and DFS2
 - I installed the following features onto **both DFS1 and DFS2** through the server manager GUI:\
`File and iSCSI Services`\
  `- File Server`\
  `- DFS Replication`
 - Next I went to create a network drive on DFS1, and got an Event Viewer error saying that the computer could not be connected, which I ignored. 
 - Within "Shared Folders" in "Shares" I created a new share on DFS1, under the file path C:\dfs1
 - When prompted if you would like to create the directory (it did not previously exist) click yes.
 - Gave Administrators full access to both network shares, and other users only read only access.
### RVTM:
 - At this point we should be able to access both \\dfs1-sysadmin\dfs1 and \\dfs2-sysadmin\dfs2 via file explorer, as well as powershell on all of our networked workstations. 
 - For the purposes of this test, we will be using powershell to access dfs1 and dfs2 and create files on both, do this with the following commands:
dir \\dfs1-sysadmin\dfs1\
echo "This is a test file" > \\dfs1-sysadmin\dfs1\dfs1test.txt
dir \\dfs2-sysadmin\dfs2\ 
echo "this is another test file" > \\dfs2-sysadmin\dfs2\dfs2test.txt
- You should be able to view and see both of these files within file explorer, and now we will move onto replication where we will be effectively removing dfs2test.txt from \\dfs2-sysadmin\dfs2 because of the mirroring that will occur reflecting the contents of dfs1.
 
### Installing DFS Remote Management Role on MGMT1, and creating namespace
 - First I installed DFS Namespace and DFS Replication roles, and then DFS Management feature under Remote Server Admin Tools for File Services (all on MGMT1).
 - Go into the File services menu in Server Manager and open the DFS Management Console to create a namespace. 
 - You will be prompted to enter the server name to create the namespace on, in this case it is MGMT1
 - After entering the correct server, you will name the share something like "dfsshare" and then change the permissions and the local path of the shared folder using the "Edit Settings" button
 - Verify the namespace was created correctly bu going into Namespaces > yournamespace > Namespace Servers to see if it's enabled and working properly. 
 - Create a new folder within your created namespace, and be sure to add the following folder targets shown below:\
`\\dfs1-sysadmin\dfs1`\
`\\dfs2-sysadmin\dfs2`
 - You will want to create a replication group to sync the folder targets if you are prompted
 - This opens another wizard, where you need to go through and verify you've added the correct existing folders, **and be sure to set a primary member to replicate from**. (in our case this was DFS1)
 - Next you will want to set your topology to full mesh, and connect all DFS parties. 
 - Upon installation everything should show with green and success

### Setting up initial Roaming User Profiles and Primary Computers ([this guide](https://srscctek.com/myfaq/content/13/64/en/how-to-setting-up-folder-redirection-&-roaming-user-profiles-in-a-windows-2012-r2-domain-step_by_stepbr-_.html) for future reference):
 - First I needed to identify which users and computers I wanted to setup and use as roaming users, as well as the specific workstations we would use the computers to login and test on.
 - In this case, I created two new users (Elon Musk and Satya Nadella) and used both of our workstations as computers to logon and test folder redirection on. 
 - Next I headed over to **Active Directory Administrative Center** to create a new security group called "FRDsysadmin", with a security group type and a global group scope. 
 - I then needed to add both of the newly created users, as well as both w1-sysadmin and w2-sysadmin to this group for the permissions we would be giving later to properly apply. 
 - I was able to check that this change effectively applied by simply going into the properties of each of these users/computers and seeing that they had become members of FRDsysadmin. 
 - I then needed to retrieve the distinguished name of both of the computers I planned on using for the roaming profiles, and did this within Active Directory Administrative Center by going into the properties of both w1 and w2 and then going into Extensions > Attribute editor and finding and copying the 'distinguishedName' into a separate word doc for later use. 
 - Then I had to go into the attribute editor for both of the users I planned to use as roaming, and copied **both** of the distinguishedNames I saved earlier into their 'msDS-PrimaryComputer' attribute.
### Editing Existing File Share and creating Folder Redirection GPO:
 - I needed to add the new group I created (FRDsysadmin) to have full control (i tried allocating fewer permissions, but this is only one that ended up working) of the dfsshare I created earlier in order for the user profiles/desktops to be stored there. 
 - Then I headed to Group Policy Management to create a new GPO under our existing forest. 
 - I disabled (unchecked) the 'Link Enabled' setting for the GPO temporarily so that the changes wouldn't take effect until everything was all set in the policy. 
 - First thing I did within the GPO was remove 'Authenticated Users' from the groups it would be applied to, and added the security group I made earlier 'FRDsysadmin'
 - Within the delegation tab I changed 'Authenticated Users' as read only as well
 - Then I went into the group policy management editor, to configure some of the more specific settings we need changed for our folder redirection and roaming users to actually take place. 
 - Under User Configuration>Policies>Windows Settings>Folder Redirection I manually went through and changed the target path for each of these folders to \\sysadmin.local\dfsshare before setting the policy removal to redirect the older back to the local user profile when the policy is removed. This was a bit tedious but I couldn't find any other way to do it faster in the time we had. 
 - I recieved several warning popups indicating that folder redirection would likely not work on Windows operating systems (like Windows XP and Server 2003, and ignored them knowing that we were working with much newer software/equipment). 
 - I then needed to go into **Computer Configuration>Policies>Administrative Templates>System>Folder Redirection**, and enable that policy. 
 - I also needed to enable **Computer Configuration>Policies>Administrative Templates>System>User Profiles> Download roaming profiles on primary computers only**
 - and finally **User Configuration>Policies>Administrative Templates>System>Folder Redirection> Redirect Folders on primary computers only**
 - Now we are able to go back and enable our GPO!
 - I then went into both Elon Musk and Satya Nadellas' user profile properties manually and changed the profile path to \\sysadmin.local\dfsshare\%username% which updated to the username of the user I was editing. 
 - In order to make sure everything had the opportunity to refresh and apply the new GPO's I restarted both mgmt1, w1, and w2. 
### RVTM:
 - In order to test that roaming user profiles had been successfully created and were storing the user's path in the right location, I went to powershell as 'elonmusk' on w1 and ran a script that I wrote for the sole purpose of testing out roaming user profiles and desktops. 
 - The script (which I go over in the demo video) basically fetches the roaming user profile locations on w2 and also shows that those users are of the roaming type. It outputs this result in a text file in documents called "userprofiles" and also creates a test file within the users desktop just to see if the text file will still be accessible on a different system. I have included the script below: \
`gwmi -computername w1-sysadmin win32_userprofile | select roamingpath,roamingconfigured | Out-File -Filepath \\sysadmin.local\dfsshare\elonmusk\documents\userprofiles.txt`\
`new-item \\sysadmin.local\dfsshare\elonmusk\desktop\desktoptest.txt`
 - A successful test is shown by the files created on w1 being present on w2 for the user that created them, and not for the other user is of the roaming type but did not create those files. 
 - It's very important to log out, and not shut down when you are trying to test this because logging out will for sure save the files you created on the desktop, while shutting down entirely is not as reliable for some reason. 

## Setting up Passwordless SSH From MGMT2 to Util-Sysadmin:
  - First we need to add a user to login as on util, and add that user to the wheel (admin) group:\
`useradd sysadmin`\
`usermod -aG wheel sysadmin`\
`passwd sysadmin`
 - Next we can allow passwordless escalation to root through /etc/sudoers.d:
 - You can either edit the existing file, or create a new one if its not there and add the following:\
`sysadmin      ALL=(ALL)      NOPASSWD:ALL`
 - Now that we can escalate to root using that account, we need to add mgmt2 public key to the authorized keys in util-sysadmin so that ansible can ssh and escalate without ever needing a password
 - Copy the id_rsa_pub that we generated earlier into the authorized users with the following:\
`ssh sysadmin@util-sysadmin mkdir -p .ssh`
 - You will need to accept the key fingerprint to continue connecting, and enter the previously defined password for the 'sysadmin' user, next we will be transferring our public key to the authorized keys folder on the targeted machine so it recognizes us and thus doesn't need a password. \
`cat .ssh/id_rsa.pub | ssh sysadmin@util-sysadmin 'cat >> .ssh/authorized_keys'`
 - Once again, you will need to enter the password for the sysadmin user, and finally we will change the permissions for the .ssh folder and authorized_keys file we created earlier. \
`ssh sysadmin@util-sysadmin "chmod 700 .ssh; chmod 640 .ssh/authorized_keys"`
### RVTM:
 - You should now be able to SSH without a password using the created 'sysadmin' user to util:\
`ssh sysadmin@util-sysadmin`\
  - Now we can test the change we made to /etc/sudoers by attempting to escalate to root without a password, shown below:\
`[sysadmin@util-sysadmin~]$ sudo -i`\
`[root@util-sysadmin~]$`

## Configuring Ansible Playbook to Install Samba on Util:
 - First we need to install the proper roles within /etc/ansible/roles using ansible-galaxy:
 - Go to your ansible folder and hit the following two commands to install:\
` ansible-galaxy install geerlingguy.repo-epel roles\`\
 `ansible-galaxy install semuadmin-samba roles\`
 - Now that we have our roles installed, we need to make an inventory.txt to tell ansible which machine we will be installing samba on, in our case we will be putting samba on Util-Sysadmin:\
`[util-samba]`\
`util-sysadmin`
 - Go into your roles folder, and create a new file (in our case I called it util-samba) and paste the following into it as a playbook for installation:
```                                                                                                                 
    - name: Provision samba role and add two shares 
      hosts: util-samba
      remote_user: sysadmin
      become: true
      become_user: root
      
      vars:
         install_samba: True
         add_shares: True
         samba_user: sambaadmin
         samba_group: smbgrp
         samba_password: <insert secure password>
         
         samba_shares:
         - name: writeshare
           path: /media/share1
           users: "@{{ samba_group }}"
           guestok: no
           writeable: yes
           browseable: yes
           readonly: no
         - name: readonlyshare
           path: /media/share2
           users: "@{{ samba_group }}"
           guestok: no
           writeable: no
           browseable: yes
           readonly: yes

      roles:
      - geerlingguy.repo-epel
      - semuadmin.samba
```
 - We are now all set to run the playbook to install samba on Util-sysadmin, be sure to run the playbook from the user whos public key is stored in authorized keys (champuser) on util, or it will not work!\
`ansible-playbook -i inventory.txt roles/util-samba`\
###  RVTM:
 - We are able to test the successful installation/configuration of samba by issuing commands to Util using smbclient, which may need to be installed on your system (in our case I did not need to install it).
 - The following command will list the name of the share, as well as it's type and any comments made. \
` smbclient -L //servername/sharename`
 - After entering the credentials for the user on util, we are presented with both of the shares (share1 and share2) stored within the /media folder on util-sysadmin, which is where we directed them to be stored in our playbook earlier on.
 
## Installing yum package on util using ansible:
 - Our passwordless ssh and inventory has already been setup, so all I had to do was create another playbook to install yum packages. 
 - I called this playbook 'apache' because that's what I chose to install because it's very easy to test using w1 or another desktop that can access a browser. 
 - The playbook for installing httpd (Apache) is as follows:

```
- name: install apache on util
  hosts: util-samba
  remote_user: sysadmin
  become: true
  become_user: root
  tasks: 
  - name: Install httpd on util
    yum:
      name: httpd
      state: present
      update_cache: true
  - name: start httpd on util
    service:
      name: httpd 
      state: started
  - name: open port 80 for access to our apache webpage
    firewalld:
      service: http
      permanent: true
      state: enabled
  - name:restart firewalld to take effect
    service: 
      name: firewalld 
      state: restarted
```
### RVTM
 - We are able to then test this playbook by going to /etc/ansible and running the following:
`ansible-playbook -i inventory.txt roles/apache`
 - We can now head over to w1 and hit `http://util-sysadmin` in the search bar to see if the apache test page comes up for us. 
## Adding Local User to Linux (util-sysadmin) box
 - I created a new playbook called AddLocalUser within the `/etc/ansible/roles` directory, and added some basic commands to create a new unprivileged local user, set a temporary password, and generate ssh keys. 
```
 - name: add local user to Linux
   hosts: util-samba
   remote_user: sysadmin
   become: true
   become_user: root
   tasks: 
     - name: Add user "Bill Gates" to util
       user: 
         name: billgates
         comment: "Visionary...but unprivileged user"
         uid: 2002
         shell: /bin/bash
         password: "{{ 'ChangeMe!' | password_hash('sha512') }}"
         generate_ssh_key: yes
         ssh_key_bits: yes
         ssh_key_file: .ssh/id_rsa
     - name: Force user billgates to change his password on first logon
       command:
         chage -d 0 billgates
```
 - I decided to add in a password change functionality with a sha512 hash for the sake of security, so that if I end up using this playbook in the future it will be easy to redeploy and users will be able to change their password upon login just by using a simple temporary password. 
### RVTM:
 - I was able to test this by first running the playbook and observe the changes being made, and then simply logging into util using the 'billgates' user and the temporary, and seeing that I was immediately prompted to change my password upon login.
 - I was able to confirm that the correct permissions were allocated to him by hitting `id` when I first logged in, where we can see his uid=2002. 

## Adding Windows Domain User 
 - I largely went off the [existing ansible documentation](https://docs.ansible.com/ansible/latest/modules/win_domain_user_module.html#synopsis) for this
 - All I had to do was add another playbook to our roles directory within /etc/ansible, where I defined the Domain Admin user we would use for adding the new user, and some specific details about our primary DC and of course details concerning the user we would be making:\
```
---
- name: Add Linus Torvalds user to Existing Windows Domain
  hosts: windows
  remote_user: stevejobs-adm
  tasks: 
    - name:
      win_domain_user:
        name: linustorvalds
        firstname: linus
        surnam: torvalds
        password: covid19!
        state: present
        ##The credentials below are for an existing domain admin account to perform the action
        domain_username: SYSADMIN\stevejobs-adm
        domain_password: covid19!
        domain_server: dc1-sysadmin
```
 - I chose not to define a group in this example to see if a group would be given by default, and the default group given is Domain Users which makes sense, and if you need to add this user to a specific group the documentation is in the same ansible doc linked above. 
 - The domain controllers and mgmt1 have already been added to the [windows] group in our `/etc/ansible/hosts` file, so all that's left to do is run the playbook with the following:\
`ansible-playbook -i hosts roles/AddDomainUser`
### RVTM:
 - We can first observe that changes were made on D1 and DC2 through the Play Recap, and then verify those changes by checking the users existing on AD through MGMT1
 - Finally we can verify that the credentials and user were properly created by logging into w1 or w2 using the credentials we defined in the playbook earlier. 

## Updating packages on Target Linux Server using apt with Ansible:
 - I decided to make a playbook for this because it's highly useful in making sure that targeted systems have updated packages on them, and thus aren't entirely vulnerable to recently disclosed security issues. 
 - Since our util box is CentOS and our mgmt2 box is ubuntu to fulfill the requirements of using apt to retrieve the updated packages I chose to make this ansible script run on our mgmt2. 
 - Within /etc/ansible/roles I created a playbook called "updatePackages" shown below:\
```
---
- name: fetch updated packages via apt on mgmt2
  hosts: mgmt2
  remote_user: champuser
  tasks: 
    - name: using apt to fetch updates
      apt: 
        upgrade: yes
        update_cache: true
      become: true
      become_user: root
```
 - The playbook will run as long as it takes to install the updates, which depending on how far outdated the specific server is can take a while. 
### RVTM:
 - After the playbook is finished running, we can test that packages were installed successfully by searching through the /var/log/dpkg.log to view recent installations:\
`cat /var/log/dpkg.log | grep 'installed'`
 - We can also slightly alter this command to see all the changes that the updates may have made by just searching for the logs for our date/time that the playbook was run. 
 `cat /var/log/dpkg.log | grep 'YYYY-MM-DD'`
## Managing DHCP1 and DHCP2 via Ansible (push updates)
 - Unfortunately I did not have time to learn how to entirely automate the setup of failover DHCP servers through ansible, so I decided to configure automatic yum package updates through ansible as an alternative. 
 - I setup passwordless SSH and escalation to root through the exact same way that I did to util earlier, and created a new playbook called 'updatePackagesCentos' within the /etc/ansible/roles directory on mgmt2:
```
---
- name: update existing packages on both dhcp servers
  hosts: dhcp
  remote_user: sysadmin
  become: true
  become_user: root
  tasks:
    - name: using yum to fetch updates
      yum: 
        name: '*'
        state: latest
```
## setting background with GPO
1. create a GPO
2. under user configuration > policies > administrative templates > desktop > desktop enable desktop wallpaper 
3. set wallpaper name to a jpg file 
4. link the GPO to the domain or OU with users

### RVTM: 
- set a new image click apply and save
- restart/sign out
- sign in 
- the new image appear as the desktop background 

## Allowing RDP with domain users
1. create GPO
2. allow 3389 inbound 
  * a. go to computer configuration > policies > windows settings > security settings > windows firewall with advanced security 
  * b. create the inbound rule allowing 3389
3. navigate to computer configuration > polices > administrative templates > windows components > remote desktop services 
  * a. in remote desktop connections client enable prompt for credentials on the client computer
  * b. in remote desktop session host > connections enable allow users to connect remotely by using remote desktop services
  * c. in remote desktop session host > security enable require user authentication for remote connections by using network level authentication
4. link to the OU that holds the computers you want to allow RDP to 

### RVTM:
- sign in to w1 or w2
- start RDP
- connect to the other option
## Linux administration through Active Directory
 - First, setup a group in AD to use with Linux (named _linuxadmin_ for future reference).
 - Bind the Linux workstation to the domain. If you look further up in this guide, we detail that process.
 - In `/etc/sudoers`, add a line with `%linuxadmin@sysadmin.local ALL=(ALL) ALL` replacing _linuxadmin_ with your group, and your domain replacing _sysadmin.local_.
## Docker
 - Follow the [Digital Ocean](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-18-04) guide to setting up Docker on Ubuntu 18.04. The rest of this guide assumes you have followed it before continuing. 
 - Create a directory for your Docker compose file. 
 - Make a file, and edit - `docker-compose.yml`.
 - If you are installing something from Docker Hub, their build document will specify what to include in your .yml file.
 - As it stands, we chose [Deluge](https://hub.docker.com/r/linuxserver/deluge/). Here is our `docker-compose.yml` file.
```
---
version: "2.1"
services:
  deluge:
    image: linuxserver/deluge
    container_name: deluge
    network_mode: host
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=timezone
      - UMASK_SET=022 
      - DELUGE_LOGLEVEL=error 
    volumes:
      - /etc/deluge.conf
      - /Torrents
    restart: unless-stopped
```
 - Feel free to change the file to fit your needs.
 - Run the file with `docker-compose up deluge`.
### RVTM:
 - You can now test your access to the Deluge instance at `http://$YOURIP:8112`
 - Default password is _deluge_.