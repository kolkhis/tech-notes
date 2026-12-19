# RHCSA Practice Exam 2

This file contains another set of practice questions for the RHCSA exam.  

These questions pose hands-on scenarios for RHEL servers with specific system 
states that need to be configured to meet different system state requirements.  




## Question 1: Configure IPv6

On Node1, configure the network interface ensXXX using a static IPv6 
configuration with the following requirements:

- IPv6 Address: `fd02::42/64`
- IPv6 Default Gateway: `fd02::1`
- IPv6 DNS Server: `fd02::222`
- DNS Search Domain: `example.local`
- Set the hostname to `node1.example.local`

Requirements:

- Apply the configuration to the existing network profile ensXXX.
- Ensure the configuration persists across reboots.

### Notes

- Identify the network interface and its associated NetworkManager profile.  
  ```bash
  nmcli conn show
  # NAME   UUID                                  TYPE      DEVICE
  # ens18  9751960c-40b6-34b3-8060-1ae5b0c5b5a6  ethernet  ens18
  # lo     def89aeb-b353-4da8-998b-21d2711a6c20  loopback  lo
  ```

The NetworkManager profile is named `ens18`, the network interface has the same
name. 

- Set the ipv6 method to `manual`
  ```bash
  sudo nmcli conn mod ens18 ipv6.method manual
  ```

- Set the IPv6 address
  ```bash
  sudo nmcli conn mod ens18 ipv6.address fd02::42/64
  # verify
  sudo nmcli conn show ens18 | grep -i ipv6.address
  ```

- Set the IPv6 gateway
  ```bash
  sudo nmcli conn mod ens18 ipv6.gateway fd02::1
  # verify
  sudo nmcli conn show ens18 | grep -i gateway
  ```

Set search domain
```bash
sudo nmcli conn mod ens18 ipv6.dns fd02::222
# verify
sudo nmcli conn show ens18 | grep -i dns
```

Set the hostname
```bash
sudo hostnamectl set-hostname node1.example.local
sudo vi /etc/hosts # add the new hostname to 127.0.0.1
# verify
hostname
```

- Bring the networkmanager profile up
  ```bash
  nmcli conn up ens18
  ```


## Question 2:
Configure Local Repository Access

On Node1, configure local YUM/DNF/RPM repository access using the installation 
media only. The repositories must include:

- BaseOS repository
- AppStream repository

Requirements:

- Mount the installation media (ISO or virtual media) persistently so it can 
  serve as a repository source.

- Configure the repositories to be available via either:
    - /etc/yum.repos.d/*.repo files or
    - dnf config-manager commands

No internet or external repositories should be used; the solution must rely 
entirely on local media.
The configuration must allow package installation with dnf install for any 
package present on the media.


### Notes

- Ensure the installation media is attached via a iso mount on the VM, then
  persistently mounted via /etc/fstab

- Create the repo file /etc/yum.repos.d/local.repo
  ```ini
  [appstream-local]
  name = Local AppStream repository
  baseurl = file:///repos/AppStream
  enabled = 1
  gpgcheck = 0
  
  [baseos-local]
  name = Local BaseOS repository
  baseurl = file:///repos/BaseOS
  enabled = 1
  gpgcheck = 0
  ```

- Disable any external repos
  ```bash
  sed -i 's/enabled = 1/enabled = 0/' /etc/yum.repos.d/redhat.repo
  ```

- Verify the repo list
  ```bash
  dnf repolist
  ```

- Test the new repos
  ```bash
  sudo dnf remove -y tree
  sudo dnf install -y tree
  ```


## Question 3: Create Users with Supplementary Group Membership

On Node1, perform the following user and group management tasks:

- Create a group named opsgrp.
- Create two user accounts named linda and michael, and configure both users to 
  belong to the supplementary group opsgrp.
- Create a user account named david with the following restrictions:
    - Must not be a member of the opsgrp group.
    - Must not have access to an interactive login shell.

Set the password for all created users to:
- devops


### Notes

- Create the group
  ```bash
  sudo groupadd opsgrp
  ```

- Create the two accounts linda/michael, both belonging to opsgrp
  ```bash
  sudo useradd -m -G opsgrp linda
  sudo useradd -m -G opsgrp michael
  ```

- Create user account 'david'. He can't be in opsgrp, nor can he have a login
  shell.   
  ```bash
  sudo useradd -s /usr/sbin/nologin david
  ```


- Set the passwords for all to `devops`
  ```bash
  sudo passwd linda
  sudo passwd michael
  sudo passwd david
  ```

