# Architecture.md

## Network Architecture


### VLANs

| Name             | VLAN Id |
| :---             |  :---:  | 
| Outside          |   10    |
| Management       |   20    |
| Data             |   30    |
| Guest            |   40    |
| Network Services |   50    | 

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

