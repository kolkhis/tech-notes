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

- Set the IPv6 address
  ```bash
  sudo nmcli conn mod ens18 ipv6.address fd02::42/64
  # verify
  sudo nmcli conn show ens18 | grep -i ipv6.address
  ```




