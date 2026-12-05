# RHCSA Practice Labs

These are a collection of labs that will cover essential RHCSA study points.

Doing these labs will be a great way to get hands-on with the tools we'll be
using in the RHCSA exam.  

!!! warning "Snapshots"

    It is highly recommended to take a snapshot of your VM before starting any of 
    these labs.  
    This will allow you to revert back to a clean state if you make a mistake.


## Configuring Apache Webserver && SELinux Contexts

This lab will have us set up and configure an Apache web server on a
non-standard port, use a non-standard directory for web site files, and 
configure SELinux to make the Apache config work, as well as allow remote 
access. 


The lab scenario is as follows.  

### Scenario

Your company wants Apache configured with the following requirements:
- Apache must listen on TCP port `8081`.
- Website files must be stored under `/srv/rhcsa-web`.
- The website must display:
  ```plaintext
  RHCSA SELinux Lab
  ```
- `/srv/rhcsa-web/uploads` must be writable by Apache.
- Remote clients must be able to access port `8081`.
- SELinux must remain enforcing.
- Everything must persist across a reboot.

Do **not** solve SELinux problems by:
- Disabling SELinux
- Leaving SELinux permissive
- Using `chcon` as the permanent solution
- Generating a custom policy with `audit2allow`

Use SELinux the correct way. Set contexts and booleans properly. This will
help to gain a deeper understanding of Apache and SELinux (and will be expected
on the RHCSA exam).  

---

It's highly recommended to attempt the lab before looking at the solution.  

??? warning "Solution Part 1: Setting up Apache"

    - Ensure the necessary packages are installed.  
      ```bash
      sudo dnf install -y httpd curl policycoreutils-python-utils
      ```

    - Create the custom document root.  
      ```bash
      sudo mkdir -p /srv/rhcsa-web/uploads
      sudo chmod 0755 /srv/rhcsa-web
      ```

    - Create the web page that will be served.  
      ```bash
      sudo vi /srv/rhcsa-web/index.html
      ```
      Add the following text to that file.  
      ```plaintext
      RHCSA SELinux Lab
      ```

    - Set the ordinary Linux permissions on the file.  
      ```bash
      sudo chmod 0644 /srv/rhcsa-web/index.html
      ```

    - Create the Apache configuration file.  
      ```bash
      sudo vi /etc/httpd/conf.d/rhcsa-lab.conf
      ```
      The config file should be as follows.  
      ```xml
      Listen 8081

      <VirtualHost *:8081>
          ServerName rhel-node1
          DocumentRoot "/srv/rhcsa-web"

          <Directory "/srv/rhcsa-web">
              AllowOverride None
              Require all granted
          </Directory>

          ErrorLog logs/rhcsa-lab-error.log
          CustomLog logs/rhcsa-lab-error.log combined
      </VirtualHost>
      ```
    - Check the syntax of the Apache webserver config.  
      ```bash
      apachectl configtest
      ```
      Look for `Syntax OK`.  

    Now Apache is set up to serve the custom document root on port 8081.  
    The next steps will require setting SELinux contexts on the new document
    root directory, enabling a specific SELinux boolean, and allowing access
    through Firewalld.  

??? warning "Solution Part 2: SELinux Configuration"

    - After Apache is set up, attempt to start it.  
      ```bash
      sudo systemctl enable --now httpd
      ```
      This will fail. SELinux doesn't normally permit `httpd_t` to bind to 
      port `8081`.  

    - Allow Apache to serve on port `8081` through SELinux.  
      ```bash
      semanage port -a -t http_port_t -p tcp 8081
      ```
        - `semanage port`: The tool used to manage port mappings for SELinux.  
        - `-a`: Add a new port mapping.  
        - `-t http_port_t`: Specify the type as `http_port_t` for this mapping.  
        - `-p tcp`: Specify the protocol as `tcp`.  
        - `8081`: The port to apply this rule to.  
        - **Side note**: This is actually an example in `man semanage-port`.
          Remember that for the exam.  

    - Set the proper contexts on the custom document root directory.  

        - Check the current contexts of the files and directories.  
          ```bash
          ls -alZ /srv/rhcsa-web
          # or, to just see the SELinux contexts
          ls -1aZ /srv/rhcsa-web
          ```
          They should be as follows:
          ```plaintext
          unconfined_u:object_r:var_t:s0 .
          system_u:object_r:var_t:s0 ..
          unconfined_u:object_r:var_t:s0 index.html
          ```

        - Check the default Apache files' contexts to see what needs to be changed.  
          ```bash
          ls -a1Z /var/www
          ```
          The directory itself:
          ```plaintext
          system_u:object_r:httpd_sys_content_t:s0 .
          system_u:object_r:var_t:s0 ..
          system_u:object_r:httpd_sys_script_exec_t:s0 cgi-bin
          system_u:object_r:httpd_sys_content_t:s0 html
          ```
          The `httpd_sys_content_t` type is needed for the Apache files.  

        - Add the context for the custom document root.  
          ```bash
          semanage fcontext -a -t httpd_sys_content_t "/srv/rhcsa-web.*"
          ```

        - Set the SELinux boolean to allow `httpd` connections remotely.  
          ```bash
          semanage boolean -m --on httpd_can_network_connect
          ```
            - `semanage boolean`: One of the tools that can modify SELinux booleans.  
            - `-m`: Modify an existing boolean.  
            - `--on`: Set the boolean to `on`.  
            - `httpd_can_network_connect`: The name of the boolean to modify.  
            - This can also be done with the other tools that SELinux provides
              to interact with booleans.  
              ```bash
              getsebool httpd_can_network_connect  # Show the current value
              setsebool -P httpd_can_network_connect
              ```
                - `-P`: Persists across reboots. This is the default behavior
                  when using `semanage boolean`.  





## Configuring Autofs/NFS

### Scenario

Your organization has an NFS server named:

- `nfs-server.lab.example.com`

It exports the directories:

- `/srv/nfs/projects`
- `/srv/nfs/users/alice`
- `/srv/nfs/users/bob`

Our lab had the following configurations:
- `rhel-node1`: NFS Server. - `192.168.4.75 nfs-server.lab.example.com nfs-server`
- `rhel-node2`: NFS Client - `192.168.4.20 node1.lab.example.com node1`

The `/etc/hosts` on both nodes were modified to include these lines.  

```bash
192.168.4.75 nfs-server.lab.example.com nfs-server
192.168.4.20 node1.lab.example.com node1
```

### Requirements

Configure the **client** so that:

- The `projects` share appears at `/shares/projects`.
- User directories appear dynamically under `/remotehome`.
- Accessing `/remotehome/alice` mounts Alice’s directory.
- Accessing `/remotehome/bob` mounts Bob’s directory.
- Mounts are read-only.
- Inactive mounts expire after 30 seconds.
- Configuration persists across reboots.
- No NFS entries are added to `/etc/fstab`.

---

### Task 1: Preflight checks

Determine whether:
- The NFS server resolves by name.
- The NFS server is reachable.
- Its exports are visible.
- The required client packages are installed.

---

### Task 2: Projects indirect map

Configure autofs so that accessing:
```bash
/shares/projects
```
mounts:
```bash
nfs-server.lab.example.com:/srv/nfs/projects
```

#### Requirements:
- Use an indirect map.
- Mount it read-only using NFSv4.
- Use a 30-second inactivity timeout.

---

### Task 3: Wildcard user map

Configure a wildcard map so that:
```bash
/remotehome/alice
```
mounts:
```bash
nfs-server.lab.example.com:/srv/nfs/users/alice
```
and:
```bash
/remotehome/bob
```
mounts:
```bash
nfs-server.lab.example.com:/srv/nfs/users/bob
```

**Do not create a separate map entry for every username.**

---

### Task 4: Persistence

Ensure autofs:

- Is running immediately.
- Starts automatically at boot.
- Still works following a reboot.


### Task 5: Demonstrate on-demand behavior

Show that:

- The NFS share is not mounted initially.
- Accessing the path triggers the mount.
- Leaving the path and waiting causes the NFS mount to expire.
- Accessing it again remounts it.

Do not remain inside the automounted directory while testing expiration. As
long as the directory is being accessed (e.g., a shell has that directory as
it's working directory), the mount will remain active.  

??? warning "Solution"

    This solution assumes that the NFS server is already set up.  


    ### Task 1: Preflight checks

    Determine whether:
    - The required client packages are installed.
      ```bash
      sudo dnf install -y nfs-utils autofs
      ```
    - The NFS server resolves by name.
      ```bash
      getent hosts nfs-server.lab.example.com
      ```
    - The NFS server is reachable.
      ```bash
      ping -c 3 nfs-server.lab.example.com
      ```
        - It is possible that the firewall on the NFS server will block the ICMP
          packets that come from `ping`, so even if this fails, the server may still be 
          reachable.  
    - Its exports are visible.
      ```bash
      showmount -e nfs-server.lab.example.com
      ```
        - `showmount -e` shows any exported shares from the given endpoint.  

    ---

    ### Task 2: Projects indirect map

    Configure autofs so that accessing `/shares/projects` mounts:
    ```bash
    nfs-server.lab.example.com:/srv/nfs/projects
    ```

    #### Requirements:
    - Use an indirect map.
    - Mount it read-only using NFSv4.
    - Use a 30-second inactivity timeout.

    #### Solution:

    - Add an entry in `/etc/auto.master` that will point `/shares` to a key in
      another file. This is the workflow to create an indirect map.  
      ```bash
      /shares /etc/auto.shares -t 30
      ```
      Using `.shares` for the `/shares` mountpoint is a typical naming
      convention.  
        - The `-t 30` ensures a 30-second timeout, meeting the last
          requirement.  

    - Create the `auto.shares` file and define its mapping. 
      ```bash
      projects   -fstype=nfs4,ro nfs-server.lab.example.com:/srv/nfs/shares/projects
      ```
        - `projects`: This is a "key" for the `auto.master` entry, not
          necessarily a path. Accessing `/shares/projects` will dynamically
          create all directories needed.  
        - `-fstype=nfs4,ro`: Set the filesystem type to NFS4 with read-only
          permissions.  
        - `nfs-server.lab.example.com:/srv/nfs/shares/projects`: This is the
          remote endpoint that will be mounted.  

    ---

    ### Task 3: Wildcard user map

    Configure a wildcard map so that `/remotehome/alice` mounts:
    ```bash
    nfs-server.lab.example.com:/srv/nfs/users/alice
    ```
    and accessing `/remotehome/bob` mounts:
    ```bash
    nfs-server.lab.example.com:/srv/nfs/users/bob
    ```
    **Do not create a separate map entry for every username.**

    #### Solution
    - Create a similar entry to the `shares` entry in `/etc/auto.master`, but
      point it to a different file.  
      ```bash
      sudo vi /etc/auto.master
      ```
      Add the following mapping.  
      ```bash
      /remotehome /etc/auto.users -t 30
      ```

    - Create the `/etc/auto.users` file.  
      ```bash
      touch /etc/auto.users
      sudo vi /etc/auto.users
      ```

    - Add the mapping using a wildcard.  
      ```bash
      * -fstype=nfs4,ro nfs-server.lab.example.com:/srv/nfs/users/&
      ```
        - `*`: This is the wildcard. It will match any local path accessed in `/remotehome`.  
        - `&`: This is the placeholder for any matched directories on the NFS share.  
        - This way, any newly created `users` directories in the NFS share will
          be accessible without needing to add more 

    ---

    ### Task 4: Persistence

    Ensure autofs:

    - Is running immediately.
    - Starts automatically at boot.
    - Still works following a reboot.

    #### Solution
    Simply enable/start the service.  
    ```bash
    sudo systemctl enable --now autofs
    ```

    ### Task 5: Demonstrate on-demand behavior

    This is mostly a verification step.  

    Show that:

    - The NFS share is not mounted initially.
      ```bash
      findmnt /shares/projects
      ```
    - There should be no mount point. Access that directory.
      ```bash
      cd /shares/projects
      ```
    - Accessing the path triggers the mount.
      ```bash
      findmnt /shares/projects
      ```
    - Leaving the path and waiting causes the NFS mount to expire.
      ```bash
      cd ~
      sleep 30
      findmnt /shares/projects
      ```
    - Accessing it again remounts it.
      ```bash
      cd /shares/projects
      findmnt /shares/projects
      ```


## Finding and Terminating Resource-Intensive Processes

For practice purposes, these resource intensive processes will be created
manually.  

### Lab Setup
First, a CPU-intensive process needs to be created. This can be a bash script 
with an infinite while loop.  

This will be `/usr/local/bin/rhcsa-cpu-hog`:
```bash
#!/bin/bash
while :; do
    :
done
```

A memory intensive process can be a simple python script.  

This will be `/usr/local/bin/rhcsa-memory-hog`:
```python
#!/usr/bin/python3

import sys
import time

mebibytes = int(sys.argv[1])
memory = bytearray(mebibytes * 1024 * 1024)

# Touch every memory page so it becomes resident in physical memory.
for offset in range(0, len(memory), 4096):
    memory[offset] = 1

time.sleep(3600)
```

Run these scripts with `nohup` and background the processes.
```bash
nohup /usr/local/bin/rhcsa-cpu-hog > /dev/null 2>&1 &
nohup /usr/local/bin/rhcsa-memory-hog > /dev/null 2>&1 &
```
This will create two processes that are saturating both CPU and memory usage.  

The task is to identify and terminate these processes without using their names
(since we already know the process names for this example).  

??? warning "Solution"
    
    Several tools can be used to identify highly resource-intensive processes.
    The `top` and `ps` commands are the quickest for exam purposes.  

    - Use `top` to identify the processes that are consuming the most CPU and memory.  
      ```bash
      top
      ```
      Look for the processes with the highest `%CPU` and `%MEM`.  
        - Use the keybindings to sort the processes by memory and CPU usage.  
            - `M` (++shift+m++): Sort by memory in descending order, highest at
              the top.  
            - `P` (++shift+p++): Sort by CPU usage in descending order, highest at
              the top.  

    - Alternatively, use `ps` with `--sort` to quickly identify the resource
      intensive processes.  
        - Identify the memory hog:
          ```bash
          ps -ef --sort %mem
          # or
          ps aux --sort %mem
          ```
        - Identify the CPU hog:
          ```bash
          ps -ef --sort %cpu
          # or
          ps aux --sort %cpu
          ```
            - This may show the `ps` process itself as the highest CPU usage. 
        - By default, this will sort in ascending order, with the highest at the
          bottom.  

    - Note their PIDs (Process IDs).  

    - Use `kill` to terminate the processes by their PIDs.  
      ```bash
      kill <PID>
      ```
      Replace `<PID>` with the actual PID of the process you want to terminate.  
        - By default `kill` sends the `SIGTERM` signal (signal 15), which asks the 
          process to terminate gracefully. 
        - If the process does not terminate with the `SIGTERM` signal, the `SIGKILL` 
          signal (signal 9) can be sent to forcefully terminate it.  
          ```bash
          kill -9 <PID>
          ```

    - Verify that the processes have been terminated by running `top` again or using `ps`.  
      ```bash
      ps -ef | grep -iE '(rhcsa-cpu-hog|rhcsa-memory-hog)'
      ```

    Using `top` is the quickest way to identify the resource-intensive
    processes. This is likely the best tool to use when doing things
    interactively. 
    The `ps` tool can be used in scripts (if automation is needed), or just for 
    more detailed output.

## SELinux Lab: Repair a Custom Apache Document Root

This lab is geared towards practicing SELinux and all the different concepts
and tools that may be used on the RHCSA exam.  

### Objectives

The objectives are to practice the following.  

- Identifying enforcing and permissive modes.  
- Temporarily changing the SELinux mode.  
- Reading file and process contexts.  
- Understanding the SELinux context formats.  
- Comparing current and expected SELinux labels.  
- Creating persistent file-context rules.  
- Applying rules with `restorecon`.  
- Understanding why `chcon` is normally not a persistent solution.  
- Verifying that SELinux remains enforcing.  

### Scenario

The web team has moved an apache website from `/var/www/html` to
`/srv/rhcsa-site`.  

The traditional Linux permissions appear correct and Apache is running, but the
site returns `403 Forbidden`.  

Diagnose and correct the problem.  

#### Requirements
- The website must remain in `/srv/rhcsa-site`.  
- SELinux must be set to `enforcing` when finished.  
- The correction must survive `restorecon` and a complete filesystem relabel.  
- Do not solve the problem by permanently making SELinux permissive.  
- Do not create a custon SELinux policy module.  

RedHat specifically documents `/srv` as normally using `var_t`, which Apache
can't read.  
The supported correction is a persistent `semanage fcontext` rule followed by
`restorecon`.  

### Lab Setup

This section is only for those who wish to build the lab themselves.  
If the lab is already set up and must be completed, move on to the next
section.  

??? warning "Lab Setup"

    ## Verify SELinux
    - Ensure SELinux is enforcing.  
      ```bash
      getenforce
      ```
      If it's anything other than **Enforcing**, edit the selinux config.  
      ```bash
      sudo vi /etc/selinux/config
      ```
      Set the following:
      ```bash
      SELINUX=enforcing
      SELINUXTYPE=targeted
      ```
    - Reboot the VM before continuing if this was not set.  

    ## Install the Required Packages
    ```bash
    sudo dnf install -y httpd policycoreutils-python-utils
    ```
    The `httpd` package is Apache, and `policycoreutils-python-utils` provides
    the `semanage` tool and other SELinux utilities.  

    ## Remove any old rule from an earlier lab  
    ```bash
    sudo semanage fcontext -d '/srv/rhcsa-site(/.*)?' 2>/dev/null || true
    ```
    This might report nothing if the rule doesn't exist.  

    ## Create the custom document root
    - Make the base directory
      ```bash
      sudo mkdir -p /srv/rhcsa-site
      ```
    - Create the web page.  
      ```bash
      sudo vi /srv/rhcsa-site/index.html
      ```
      Add the line:
      ```plaintext
      SELinux lab completed successfully.  
      ```
    - Configure ordinary permissions
      ```bash
      sudo chmod 755 /srv/rhcsa-site
      sudo chmod 644 /srv/rhcsa-site/index.html
      ```
    - Ensure that the deliberately incorrect SELinux type is present  
      ```bash
      sudo chcon -R -t var_t /srv/rhcsa-site
      ```

    ## Configure Apache
    - Create a config file
      ```bash
      sudo touch /etc/httpd/conf.d/rhcsa-site.conf
      sudo vi /etc/httpd/conf.d/rhcsa-site.conf
      ```
      Add the following configuration
      ```xml
      DocumentRoot "/srv/rhcsa-site"
      <Directory "/srv/rhcsa-site">
          AllowOverride None
          Require all granted
      </Directory>
      ```
    - Check the configuration  
      ```bash
      sudo httpd -t
      ```
      This should output `Syntax OK`.  

    - Start/enable Apache.  
      ```bash
      sudo systemctl enable --now httpd
      ```

    ## Verify that the failure exists
    ```bash
    curl -I http://localhost
    ```
    The response should be:
    ```plaintext
    HTTP/1.1 403 Forbidden
    ```
    The lab is ready.  

### Assignment

Tasks for this lab are as follows.  
- Verify the current SELinux mode.  
- Verify that Apache is active.  
- Verify the website's traditional Linux permissions and ownership.  
- Identify the SELinux contexts of the following files:
    - `/srv`
    - `/srv/rhcsa-site`
    - `/srv/rhcsa-site/index.html`
    - `/var/www/html`
- Indentify the SELinux domain in which Apache runs. 
- Temporarily switch SELinux to permissive mode and test the website.  
- Return SELinux to enforcing mode immediately.  
- Determine the appropriate SELinux type for static Apache content.  
- Create a persistent file-context rule for `/srv/rhcsa-site` **and everything
  below it**.  
- Apply the new rule recursively.  
- Confirm that Apache can serve the site while SELinux is enforcing.  
- Demonstrate that the correction survives an incorrect temporary label.  
- Leave Apache running and SELinux enforcing.  

**Time limit: 25 minutes**.  

<!-- TODO: Add solution key -->

```bash
sudo semanage fcontext -a -t httpd_sys_content_t '/srv/rhcsa-site(/.*)?'
restorecon -R /srv/rhcsa-site
```

## LVM Lab

This lab covers the current RHEL 10 RHCSA exam objectives involving
the following topics:

- GPT partitions
- Creating and removing physical volumes
- Creating and extending volume groups
- Creating and deleting logical volumes
- Creating an XFS filesystem
- Persistent mounting by UUID
- Adding storage non-destructively
- Extending a logical volume and its filesystem
- Creating persistent swap
- Migrating data away from a physical volume
- Removing a physical volume without losing data
- Verifying everything after reboot

### Lab Setup

Ignore this section if following along during a live session.  

??? warning "Lab Setup"

    This lab was intended to be set up on a RHEL 10 VM on Proxmox.  
    The setup simply includes adding 3 virtual disks to the VM, each 4 GiB in
    size.  
    From the Proxmox web UI, go to the VM's "Hardware" tab, click "Add", select
    the storage pool to use, and click "Add". Repeat 2 more times.  
    When finished, run `lsblk` on the VM to check that the disks were added.
    There should be 3 additional disks:
    ```bash
    /dev/sdb
    /dev/sdc
    /dev/sdd
    ```
    If using a different hypervisor, use the procedure for that platform to add
    3 virtual disks in the same manner.  

    Additionally, ensure that the LVM tools are installed and available for
    use.
    ```bash
    sudo dnf install -y lvm2
    ```
    That's all that is required as far as lab setup for this lab.  



### Lab Scenario

You administer a RHEL 10 server that requires new storage for project data.

Configure the system to meet these requirements:

1. Use the first unused disk to create an LVM physical volume.
2. Create a volume group named `vgdata`.
3. Create a 1 GiB logical volume named `lvprojects`.
4. Format `lvprojects` with XFS.
5. Give the filesystem the label `PROJECTS`.
6. Mount it persistently at `/projects` using its UUID.
7. Create a temporary 300 MiB logical volume named `lvtemp`.
8. Delete `lvtemp` after verifying it exists.
9. Add the second unused disk to `vgdata`.
10. Extend `lvprojects` by 1 GiB without losing existing data.
11. Grow the XFS filesystem to use the additional space.
12. Create a 512 MiB logical volume named `lvswap`.
13. Configure it as persistent swap.
14. Add the third disk to `vgdata`.
15. Move all allocated extents away from the first physical volume.
16. Remove the first physical volume from `vgdata`.
17. Remove its LVM physical-volume label.
18. Reboot and verify:
    - `/projects` is mounted.
    - The existing data is intact.
    - The swap logical volume is active.
    - The removed physical volume is no longer part of LVM.

Do not delete or modify the operating-system disk.


??? warning "Solution"

    This is just a sequence of commands to complete the lab. Explanations may
    come at a later point.  
    ```bash
    sudo pvcreate /dev/sdb
    sudo vgcreate vgdata /dev/sdb
    sudo lvcreate vgdata -L 1G --name lvprojects
    sudo mkfs.xfs -L PROJECTS /dev/mapper/vgdata-lvprojects # steps 4 and 5 
    # mounting
    sudo mkdir -p /projects
    sudo vi /etc/fstab
    # Add:
    # UUID=2c9e5723-835f-41c4-a0bb-d7a49a23aab8 /projects               xfs     defaults        0 0
    sudo lvcreate vgdata -L 300M -n lvtemp
    sudo lvs
    sudo lvremove vgdata/lvtemp

    sudo pvcreate /dev/sdc
    sudo vgextend vgdata /dev/sdc
    sudo lvextend -L +1G vgdata/lvprojects
    sudo xfs_growfs /dev/mapper/vgdata-lvprojects

    sudo lvcreate vgdata -L 512M -n lvswap
    sudo mkswap /dev/mapper/vgdata-lvswap
    sudo vi /etc/fstab

    # Add:
    # UUID=5d2ef2b0-ff80-4707-b278-12213bbddda0 none swap defaults 0 0
    sudo systemctl daemon-reload
    sudo swapon -a
    sudo swapon --show

    # Adding third disk to VG
    sudo pvcreate /dev/sdd
    sudo vgextend vgdata /dev/sdd

    # Move allocated extents away from /dev/sdb
    sudo pvmove /dev/sdb

    # Remove first PV from VG
    sudo vgreduce vgdata /dev/sdb

    # Remove PV label
    sudo pvremove /dev/sdb

    sudo systemctl reboot
    ```

    When rebooting, it seems that the kernel may relabel the disk that was removed
    from LVM. 

    With 3 disks: 
    - `/dev/sdb`
    - `/dev/sdc`
    - `/dev/sdd`

    The `/dev/sdb` disk is removed from LVM during the lab. 
    After reboot it shows as still part of LVM, and `/dev/sdc` is now the disk that 
    was removed.

    This is likely due to the kernel relabeling the disks.  


## Collaborative Project Directory Lab (Users/Groups)

This lab's goal is to build a collaborative project directory.  

Topics covered:
- User management
- Group management
- Permissions  
- ACL

### Scenario
A development team needs a shared directory on `node1`.

Configure the system according to these requirements:

1. Create a group named `opsproject` with GID `4500`.

2. Create these users with home directories and Bash as their login shell:
    - `dev1`
        - UID: `4501`
        - Supplementary member of `opsproject`
    - `dev2`
        - UID `4502`
        - Supplementary member of `opsproject`
    - `audit1`
        - UID: `4503`
        - Must **not** belong to `opsproject`.  

3. Configure `dev1` with:
    - Minimum password age: 1 day
    - Maximum password age: 60 days
    - Warning period: 7 days

4. Create this shared directory:
    - `/srv/opsproject`

5. Configure the directory so that:
    - `root` owns the directory.
    - `opsproject` is the group owner.
    - Members of `opsproject` have full access.
    - Everyone else has no access.
    - New files inherit the `opsproject` group.
    - Group members create group-writable files when using the directory.

6. Demonstrate that:
    - `dev1` can create a file.
    - `dev2` can modify that file.
    - `audit1` cannot access the directory.

??? warning "Solution"

    1. Create the `opsproject` group.  
       ```bash
       groupadd -g 4500 opsproject
       ```

    2. Create the user accounts with home directories.  
        - Create `dev1` with UID of `4501` and `opsproject` as a supplementary group.  
          ```bash
          useradd -m -G opsproject -u 4501 dev1
          ```
        - Create `dev2` with UID of `4502` and `opsproject` as a supplementary group.  
          ```bash
          useradd -m -G opsproject -u 4502 dev2
          ```
        - Create `audit1` with UID of `4503`.  
          ```bash
          useradd -m -u 4503 audit1
          ```

    3. Configure password rules for `dev1`.  
        - Minimum password age: 1 day
        - Maximum password age: 60 days
        - Warning period: 7 days
          ```bash
          passwd -n 1 -x 60 -w 7 dev1
          ```
            - `-n` (`--mindays`): Defines the minimum password age.  
            - `-x` (`--maxdays`): Defines the maximum password age.  
            - `-w` (`--warndays`): Defines the warning period.  
        - This can also be achieved with the `chage` tool.  

    4. Create this shared directory:
        - `/srv/opsproject`
          ```bash
          mkdir -p /srv/opsroject
          ```

    5. Configure the directory so that:
        - `root` owns the directory.
        - `opsproject` is the group owner.
          ```bash
          chown root:opsproject /srv/opsproject
          ```
        - Members of `opsproject` have full access.
        - Everyone else has no access.
        - New files inherit the `opsproject` group.
          ```bash
          chmod 2770 /srv/opsproject
          ```
            - The leading `2` represents the SETGID bit, which causes all new files in a
              directory to inherit group ownership.  
        - Group members create group-writable files when using the directory.
            - This is not as simple as setting a permission bit. This must be
              done through Access Control List (ACL) settings.  
            - Use the `setfacl` command to configure the ACL rules for this
              directory.  
              ```bash
              setfacl -m d:u::rwx,d:g::rwx,d:m::rwx,d:o::--- /srv/opsproject
              ```
                - `-m`: The "modify" option, this specifies modification of the ACL of a file or directory.  
                  This option is followed by an ACL.  
                - `d:u::rwx,d:g::rwx,d:m::rwx,d:o::---`: The ACL to set on the
                  directory.  
                  This specifies several ACL entries, each separated by a comma (`,`). 

    6. Demonstrate that:
        - `dev1` can create a file.
          ```bash
          su - dev1
          touch /srv/opsproject/dev1-file.txt
          ```
        - `dev2` can modify that file.
          ```bash
          su - dev2
          echo "Dev2 was here" > /srv/opsproject/dev1-file.txt
          ```
        - `audit1` cannot access the directory.
          ```bash
          su - audit1
          cd /srv/opsproject
          ```



### Post-Lab Discussion Questions


Try to answer these questions. No solution key is provided here, so look up the
answers if needed after answering them.  

1. What would happen if `usermod -G` were used without `-a`?
2. Why is the execute permission required on a directory?
3. What does set-GID do on a directory?
4. Why doesn't set-GID guarantee group-write permission?
5. What is the difference between a user's primary group and supplementary groups?  
6. Why can root ownership remain on `status.txt` after changing its group?
7. Why should you inspect the entire path rather than only the final file?


## Schedule a System Health Report

This lab covers the following RHCSA exam objectives.

- Installing RPM packages
- Writing a small Bash script
- Scheduling a one-time job with `at`
- Scheduling a recurring cron job
- Creating a systemd service
- Creating and enabling a systemd timer
- Examining service logs
- Troubleshooting a failed service
- Ensuring configuration persistence

### Scenario

The operations team wants a basic system health report.

Configure the server to meet these requirements:

1. Install the software needed for `at` and `cron`.
2. Ensure the `atd` and `crond` services start automatically.
3. Create an executable script named:
   ```bash
   /usr/local/sbin/rhcsa-health-report
   ```
4. Each execution must create a timestamped report under:
   ```bash
   /var/log/rhcsa-health
   ```
5. Each report must contain:
   - Current date and time
   - Hostname
   - Uptime and load average
   - Memory usage
   - Root-filesystem usage
6. Schedule a one-time at job that writes the current date to:
   ```bash
   /var/tmp/rhcsa-at-proof.txt
   ```
7. Create a cron job that records the current date every five minutes in:
   ```bash
   /var/tmp/rhcsa-cron-proof.log
   ```
8. Create a systemd service and timer that run the health-report script.
9. Initially configure the timer to run every minute for testing.
10. After verifying it, change the timer to run every day at `02:15`.
11. Ensure missed timer runs execute when the server starts again.
12. Verify the schedules and examine their logs.

??? warning "Solution"
    
    ## WORK IN PROGRESS
    1. Install the software needed for `at` and `cron`.
       ```bash
       dnf install -y at cronie
       ```
        - `at` provides the one-time scheduling tool.  
        - `cronie` provides the `crond` daemon.  
        - These tools are installed by default on RHEL 10, and likely other
          version.  
    2. Ensure the `atd` and `crond` services start automatically.
       ```bash
       sudo systemctl enable --now atd crond
       ```
    3. Create an executable script named `/usr/local/sbin/rhcsa-health-report`:
       ```bash
       /usr/local/sbin/rhcsa-health-report
       ```
    4. Each execution must create a timestamped report under:
       ```bash
       /var/log/rhcsa-health
       ```
    5. Each report must contain:
       - Current date and time
       - Hostname
       - Uptime and load average
       - Memory usage
       - Root-filesystem usage
    6. Schedule a one-time at job that writes the current date to:
       ```bash
       /var/tmp/rhcsa-at-proof.txt
       ```
    7. Create a cron job that records the current date every five minutes in:
       ```bash
       /var/tmp/rhcsa-cron-proof.log
       ```
    8. Create a systemd service and timer that run the health-report script.
    9. Initially configure the timer to run every minute for testing.
    10. After verifying it, change the timer to run every day at `02:15`.
    11. Ensure missed timer runs execute when the server starts again.
    12. Verify the schedules and examine their logs.

    



## Repository Rescue and Package Audit

This lab targets several objectives not covered much:

- Configuring RPM repositories
- Installing and removing RPM packages
- Installing an RPM from a local file
- Querying the RPM database
- Creating tar archives with bzip2 compression
- Using grep and regular expressions
- Creating hard and symbolic links
- Finding and using system documentation
- Writing a Bash script using arguments, loops, conditions, and command substitution

These are all part of the current RHEL 10 RHCSA objectives (EX200).  

Requirement: Attach the full RHEL 10 installation DVD ISO to each VM.


### Scenario

A server has been placed on an isolated network and cannot reach Red Hat's 
online repositories.

You must configure the attached RHEL 10 DVD as a persistent local software 
source, install and inspect packages, back up the repository configuration, and 
create a package-auditing script.

Do not use a GUI.


### Tasks

#### Task 1: Inspect the system

1. Whether the RHEL installation DVD is visible.
2. The device name of the DVD.
3. Its filesystem type and UUID.
4. Which DNF repositories are currently enabled.


#### Task 2: Mount the installation DVD

Create the mount point:
```bash
/repo
```

Mount the RHEL installation DVD there.

Verify that the directories exist:
```bash
/repo/BaseOS
/repo/AppStream
```

Each should contain a `repodata` directory.

Make the mount persistent across reboot using `/etc/fstab`.

Test your `/etc/fstab` entry without rebooting.

<!-- UUID=2026-11-04-16-45-01-00               /repo                   iso9660 defaults        0 0 -->

#### Task 3: Configure local DNF repos

Create a repo file:
```bash
/etc/yum.repos.d/rhel-local.repo
```
Define two repos:
1. local-baseos (`file:///repo/BaseOS`)
1. local-appstream (`file:///repo/AppStream`)

Requirements:
- Both repositories must be enabled.
- Disable GPG checking for this practice repository.
- Do not delete existing repository files.
- Clean the DNF cache afterward.
- Verify that both repositories appear in the enabled repository list.

#### Task 4: Prove the local repos work

Using only the two local repositories:

1. Display information about the `tree` package.
2. Install tree.
3. Determine which RPM package owns `/usr/bin/tree`.
<!-- rpm -ql tree -->

4. Display all files installed by that package.
<!-- rpm -ql tree -->

5. Display the package’s:
   - Name
   - Version
   - Release
   - Architecture

6. Remove tree.
7. Verify that it is no longer installed.

Your commands must not accidentally use an online repository.



#### Task 5: Install from a local RPM file

Locate the tree RPM somewhere underneath `/repo`.

Install it by giving DNF the path to the RPM file rather than its package name.

Verify that tree works:
```bash
tree --version
```

<!-- ls -alh /repo/BaseOS/Packages/tree-2.1.0-8.el10.x86_64.rpm -->
<!-- sudo rpm -i /repo/BaseOS/Packages/tree-2.1.0-8.el10.x86_64.rpm -->


#### Task 6: Search repository configuration
Use `grep` with an extended regular expression to search every .repo file for 
active lines defining any of the following:

- baseurl
- enabled
- gpgcheck

Requirements:

- Include filenames in the output.
- Do not match commented lines.
- Redirect the results into:
  ```bash
  /root/repository-settings.txt
  ```
- Redirect error messages into:
  ```bash
  /root/repository-errors.txt
  ```

<!-- grep -in -E '(baseurl|enabled|gpgcheck)' /etc/**/*.repo > -->
<!-- grep -in -E '^([^#]).*(baseurl|enabled|gpgcheck)' /etc/**/*.repo -->


#### Task 7: Work with links

Using `/root/repository-settings.txt` as the original file:

1. Create a hard link named:
   ```bash
   /root/repository-settings.hard
   ```

2. Create a symbolic link named:
   ```bash
   /root/repository-settings.current
   ```

3. Demonstrate that the original and hard link share an inode.

4. Demonstrate where the symbolic link points.

5. Append a line through the hard link and confirm that it appears in the original file.



#### Task 8: Back up the repository configuration
Create a bzip2-compressed archive named:
```bash
/root/dnf-config-backup.tar.bz2
```

It must contain:
```bash
/etc/yum.repos.d
/etc/dnf
```

Then:

1. List the archive contents without extracting it.
<!-- tar -tjf ./dnf-config-backup.tar.bz2 -->

2. Extract it underneath:
   ```bash
   /var/tmp/dnf-restore
   ```
3. Confirm that the restored local repository file exists.

#### Task 9: Create a package-audit script

Create:
```bash
/usr/local/sbin/package-audit
```

The script must:
- Use Bash.
- Accept one or more package names as command-line arguments.
- Print a usage message if no arguments are supplied.
- Exit with status 2 if no arguments are supplied.
- Use a loop to process every argument.
- Determine whether each package is installed.
- Print the installed package's full version when present.
- Print NOT INSTALLED when absent.
- Use command substitution to capture RPM output.

Example:
```bash
# package-audit bash tree httpd imaginary-package
bash-5.x.x-x.el10.x86_64
tree-2.x.x-x.el10.x86_64
httpd: NOT INSTALLED
imaginary-package: NOT INSTALLED
```

Make the script executable.

<!-- #!/bin/bash -->
<!-- declare -a pkgs -->
<!-- if [[ -z $1 ]]; then -->
<!--         printf "Usage: Supply one or more package names\n" -->
<!--         exit 2 -->
<!-- fi -->
<!-- while [[ -n $1 ]]; do -->
<!--         pkgs=("${pkgs[@]}" $1) -->
<!--         shift -->
<!-- done -->
<!-- for pkg in "${pkgs[@]}"; do -->
<!--         installed="$(rpm -q "$pkg")" -->
<!--         if [[ $installed =~ .*not[[:space:]]installed.* ]]; then -->
<!--                 printf "%s: NOT INSTALLED\n" "$pkg" -->
<!--         else -->
<!--                 printf "%s\n" "$installed" -->
<!--         fi -->
<!-- done -->


#### Final verification
Reboot the VM.

After reboot, confirm:
```bash
findmnt /repo
dnf repolist
dnf --disablerepo='*' \
    --enablerepo='local-baseos,local-appstream' \
    info tree

/usr/local/sbin/package-audit bash tree imaginary-package
tar -tjf /root/dnf-config-backup.tar.bz2
```

