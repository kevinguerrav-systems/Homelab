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

