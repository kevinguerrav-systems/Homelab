# Architecture.md

## Network Architecture


### Critical Services

Planning to implement HA on most of these, but I first want to get automated configuration setup

| Type            | Service   | VM Name | VM Host    |  HA   |
| :---            | :---      | :---    | :---       | :---: |
| Firewall/Router | VyOS      | VyOS-01 | Epimetheus |  No   |
| DHCP            | ISC Kea   | DHCP-01 | Epimetheus |  No   |
| DNS             | ISC Bind9 | DNS-01  | Epimetheus |  No   |

### VLANs

| Name             | VLAN Id | Subnet         |
| :---             |  :---:  | :---:          |
| Outside          |   10    | 192.168.1.0/24 |
| Management       |   20    | 10.20.0.0/24   |
| Data             |   30    | 10.30.0.0/24   |
| Guest            |   40    | 10.40.0.0/24   |
| Network Services |   50    | 10.50.0.0/24   |

### Firewall Security Zones

| Source/Destination | MGMT        | DATA         | GUEST       | NET-SRV     | OUTSISDE | LOCAL        |
| :---               | :--:        | :---:        | :---:       | :---:       | :---:    | :---:        | 
| MGMT               | --          | Allow        | Allow       | Allow       | Allow    | Allow        |
| DATA               | Return only |  --          | Allow       | Allow       | Allow    | Allow        |
| GUEST              | Return only | Return only  | --          | Allow       | Allow    | Allow        |
| NET-SRV            | Allow       | Allow        | Allow       | --          | Allow    | Allow        | 
| OUTSIDE            | Return only | Return only  | Return only | Return only | --       | Return only  | 
| LOCAL              | Allow       | Allow        | Allow       | Allow       | Allow    | --           |



## Planned

Pygmalion - DHCP + pxe
Menothius - Compute, third host?
Hecate - DNS
Themis - IPAM
Daedalus - Ansible + terraform
Hephaestus - Ansible

netdisco
librenms

## Notes

### VyOS LOCAL zone firewall ruleset incomplete
 As of 2026-12-21, VyOS firewall security zones are configured on a member interface basis. This does not imply that a packet originating from one subnet must necessarily abide to the security ruleset applied to the respective destination subnet, as again, these zones are set by interface. Currently, a device in the Guest subnet can talk to the SSH port of VyOS-01 (10.20.0.254) despite the GUEST-TO-MGMT ruleset being set to RETURN ONLY, as it is actually correctly following the GUEST-TO-LOCAL ruleset. 

This a pretty big oversight, but I have not yet implemented a fix, due to the fact that devices in the Guest subnet need to send unicast DHCP traffic to the VyOS firewall for DHCP relay dring lease renewals. Technically, I don't think this is a problem for initial discovery, as that traffic is l2 broadcast and unicast (as the DHCPREQUEST transaction takes place). 

I'll look into possible solutions as this homelab matures, but unathorized guest traffic to the VyOS is not a major concern, as the only potential attack surface on any of the VyOS IP addresses is SSH, and it's already protected via password authentication (need to also change this public key authentication)
