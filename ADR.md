# Architectural Decision Record

## 2026-12-21 

### VyOS LOCAL zone firewall ruleset incomplete

#### Summary
* Potential Impact: Unauthorized SSH access on `VyOS-01` from Guest VLAN
* Potential Mitigation Strategy: Specify rulesets for traffic between `LOCAL` and each security zone
* Trigger to Revisit: When Guest WLAN gets actual users

#### Context
Currently, VyOS firewall security zones are configured on a per-interface basis. This does not imply that a packet originating from one subnet evaluates against the security ruleset applied to the respective destination subnet. For example, a device in the Guest subnet can currently reach SSH on `VyOS-01` (`10.20.0.254`). Even though the `GUEST-TO-MGMT` ruleset is configured to return only established traffic, the packet targets an IP owned by the router itself, meaning VyOS evaluates it against the `GUEST-TO-LOCAL` ruleset instead. 

While this is a significant oversight, I have not yet implemented a fix, because devices in the Guest subnet require unicast access to the firewall's DHCP relay during lease renewals. I don't believe this is a problem, as traffic for initial discovery (DHCPDISCOVER) is L2 broadcast and unicast (DHCPREQUEST). 

I'll look into possible solutions as this homelab matures, but unauthorized guest traffic to VyOS is not a major concern, as the only potential attack surface on any of the VyOS IP addresses is SSH, and it's already protected via password authentication (I'm planning to configure public key auth as well)

