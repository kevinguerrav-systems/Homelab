# Architectural Desicion Record

## 2026-12-21 

### VyOS LOCAL zone firewall ruleset incomplete
Currently, VyOS firewall security zones are configured on a per-interface basis. This does not imply that a packet originating from one subnet evaluates against the security ruleset applied to the respective destination subnet. For example, a device in the Guest subnet can currently reach SSH on `VyOS-01` (`10.20.0.254`). Even though the GUEST-TO-MGMT ruleset is being configured to return only established traffic, the packet targets an IP owned by the router itself, meaning VyOS evaluates it against the GUEST-TO-LOCAL ruleset instead. 

While this is a significant oversight, I have not yet implemented a fix, because devices in the Guest subnet require unicast access to the firewall's DHCP relay during lease renewals. Technically, I don't think this is a problem for initial discovery, as that traffic is l2 broadcast and unicast (as the DHCPREQUEST transaction takes place). 

I'll look into possible solutions as this homelab matures, but unathorized guest traffic to the VyOS is not a major concern, as the only potential attack surface on any of the VyOS IP addresses is SSH, and it's already protected via password authentication (need to also change this public key authentication)
