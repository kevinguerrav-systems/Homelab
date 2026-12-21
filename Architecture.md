# Architecture.md

## Network Architecture

### Firewall Security Zones

| Source/Destination | MGMT | DATA | GUEST | OUTSISDE | LOCAL |
| :--- | :---: | :---: | :---: | :---: | ---: |
| MGMT | -- | Allow | Allow | Allow | Allow |


## Planned

Pygmalion - DHCP + pxe
Menothius - Compute, third host?
Hecate - DNS
Themis - IPAM
Daedalus - Ansible + terraform
Hephaestus - Ansible

netdisco
librenms

