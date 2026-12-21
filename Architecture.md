# Architecture.md

## Network Architecture


### VLANs

| Name             | VLAN Id | Subnet         |
| :---             |  :---:  | :---:          |
| Outside          |   10    | 192.168.1.0/24 |
| Management       |   20    | 10.20.0.0/24   |
| Data             |   30    | 10.30.0.0/24   |
| Guest            |   40    | 10.40.0.0/24   |
| Network Services |   50    | 10.50.0.0/24   |

### Firewall Security Zones

| Source/Destination | MGMT        | DATA         | GUEST        |  NET-SRV     |  OUTSISDE | LOCAL           |
| :---               | :--:        | :---:        | :---:        |  :---:       |  :---:    | :---:           | 
| MGMT               | --          | Allow        | Allow        |  Allow       |  Allow    | Allow           | 
| DATA               | Return only |  --          | Allow        |  Allow       |  Allow    | Net relays only |
| GUEST              | Return only | Return only  | --           |  Allow       |  Allow    | Net relays only |
| NET-SRV            | Allow       | Allow        | Allow        |  --          |  Allow    | Net relays only |
| Outside            | Return only | Return only  | Return only  |  Return only |  --       | Limited?        |



## Planned

Pygmalion - DHCP + pxe
Menothius - Compute, third host?
Hecate - DNS
Themis - IPAM
Daedalus - Ansible + terraform
Hephaestus - Ansible

netdisco
librenms

