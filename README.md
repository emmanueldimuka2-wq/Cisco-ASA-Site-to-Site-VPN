# Cisco ASA site-to-site VPN lab

I built a two-site network in Cisco Packet Tracer using two ASA 5505 firewalls. The goal is to carry traffic between PC0 and the two laptops over an IPsec tunnel and verify encryption on both firewalls.

**Both sites successfully initiated pings across the VPN.** All 16 requests in the final four runs received replies. Earlier failures and the troubleshooting steps are documented below.

| Direction | Replies in final two runs | Loss | Average round trip by run |
| --- | ---: | ---: | --- |
| [PC0 → Laptop0](screenshots/pc0-to-laptop0.png) | 8/8 | 0% | 13 ms, 15 ms |
| [Laptop0 → PC0](screenshots/laptop0-to-pc0.png) | 8/8 | 0% | 15 ms, 14 ms |

## IPsec verification

On ASA0, `show crypto ipsec sa` showed the same inbound and outbound ESP associations across both captures. The counters grew in both directions during troubleshooting.

| ASA0 packet counter | Earlier | Final | Change |
| --- | ---: | ---: | ---: |
| Encrypted | 8 | 28 | +20 |
| Decrypted | 11 | 31 | +20 |
| Send / receive errors | 0 / 0 | 0 / 0 | 0 / 0 |

These cumulative counts cover more than the final ping tests. The ping results demonstrate end-to-end connectivity, while the counters show IPsec processing on the firewall. Both firewalls confirmed that they copied their running configurations to startup configuration. ASA0 copied 2,017 bytes and ASA1 copied 1,839 bytes.

## Network topology

```mermaid
flowchart TD
  subgraph A["Site A"]
    PC["PC0"] --- S0["Switch0 · Catalyst 2960-24TT"]
    S0 --- F0["ASA0 · Cisco ASA 5505"]
  end
  F0 ---|Direct Ethernet link| F1
  subgraph B["Site B"]
    F1["ASA1 · Cisco ASA 5505"] --- S1["Switch1 · Catalyst 2960-24TT"]
    S1 --- L0["Laptop0"]
    S1 --- L1["Laptop1"]
  end
```

The two firewalls connect directly in this simulation. The link indicators show physical connectivity. To demonstrate IPsec protection, compare the firewall counters before and after sending traffic between sites.

## ASA0 initial results

| Interface | Address | State | Role |
| --- | --- | --- | --- |
| VLAN 1 | 192.168.1.1/24 | up/up | Site A LAN |
| VLAN 2 | 203.0.113.1/30 | up/up | Link to ASA1 |

ASA0 has a static route to Site B (192.168.2.0/24) via 203.0.113.2 on the outside interface. This specific route covers Site B even without a default route.

The first check showed no IKEv1, IKEv2 or IPsec security associations on ASA0.

[Interfaces and routes](screenshots/asa0-routes.png) · [Initial VPN state](screenshots/asa0-vpn.png)

## Initial endpoint checks

| Device | FastEthernet0 IPv4 | Default gateway |
| --- | --- | --- |
| PC0 | 192.168.1.5/24 | 192.168.1.1 |
| Laptop0 | Unassigned (0.0.0.0) | None |
| Laptop1 | Link-local (169.254.74.9/16) | None |

PC0 uses ASA0 as its gateway. Neither laptop has an address on the 192.168.2.0/24 network in ASA0's static route. Before testing IPsec, verify ASA1's inside address and mask, then configure the laptops and check local connectivity.

## ASA1 configuration review

Laptop0 later showed DHCP selected and a self-assigned address of 169.254.88.173/16. Both laptops lacked an IPv4 gateway.

The exported ASA1 running configuration showed **no IPv4 address on VLAN 1 (inside)**. VLAN 2 (outside) had 203.0.113.2/30. The LAN object defines 192.168.2.0/24 but does not assign a gateway address.

After the configuration merge, ASA1's running configuration showed 192.168.2.1/24 on VLAN 1. It also showed a static route to 192.168.1.0/24 via 203.0.113.1 on the outside interface. Laptop0 retried DHCP after the change and displayed `DHCP request failed.` The gateway field remained 0.0.0.0.  The revised simulation and VPN traffic have yet to be verified.

## DHCP recovery on Site B

After the pool change, Laptop0 reported a successful DHCP request. It received 192.168.2.10/24 with ASA1 (192.168.2.1) as its default gateway. No DNS server was assigned. Laptop1 received 192.168.2.11/24 through DHCP with the same gateway.

Laptop0 received all four replies from 192.168.2.1 (0% loss, 2 ms average).

## Cross-site test from Laptop0

Laptop0 (192.168.2.10) sent two sets of four echo requests to PC0 (192.168.1.5). Neither test received a reply (0/8 overall).

ASA0 showed one active IKEv1 LAN-to-LAN association with 203.0.113.2 as the peer. ASA0 was the responder in QM_IDLE. At the same check, `show crypto ipsec sa` reported no IPsec associations. Encrypted forwarding was unverified at this stage.

ASA1 showed the corresponding active IKEv1 session as initiator and no IPsec associations. Initially both outside crypto maps used VPN_TRAFFIC and matching transform sets. ASA1's first matching rule selects all IP traffic from Site B to Site A, while ASA0 selects only ICMP. Both firewalls were then configured to use mirrored SITE_VPN selectors for IP traffic between the two LANs.

## Test after changing the VPN selectors

Laptop0 received no replies from PC0 in two four-request tests. ASA1 now listed inbound and outbound IPsec identifiers for peer 203.0.113.1.

| ASA1 counter | Observed value |
| --- | ---: |
| Encapsulated / encrypted | 3 / 3 |
| Decapsulated / decrypted | 0 / 0 |
| Send / receive errors | 1 / 0 |

A later check on ASA0 showed 8 packets encrypted, 11 decrypted and zero send or receive errors. Its inbound and outbound ESP identifiers matched the opposite directions on ASA1. The two snapshots were taken at different times, so their counts cannot be compared directly. The counters alone do not identify individual echo replies.

## Reverse-direction test

PC0 (192.168.1.5/24) received four of four replies from its gateway (192.168.1.1), averaging 1 ms. Two ping tests to Laptop0 (192.168.2.10) returned zero of eight replies. Both endpoints reached their own gateways, but cross-site pings failed in both directions. Packet Tracer Simulation Mode traced the return packet to ASA0.

## Why the reply stopped

ASA0 matched the ESP security association and decrypted an ICMP echo reply from Laptop0 (192.168.2.10) to PC0 (192.168.1.5). It found a forwarding entry, then reported that lower-to-higher security traffic required an explicit permit. ASA0 had an OUTSIDE_IN list defined but no inbound binding on the outside interface in the captured configuration.

## Connectivity after the ASA0 policy change

The change targeted inbound ICMP from 192.168.2.0/24 to 192.168.1.0/24 on ASA0's outside interface. PC0 first received one reply out of four. The following two tests to Laptop0 returned all eight replies.

| PC0 to 192.168.2.10 | Replies | Loss | Average round trip |
| --- | ---: | ---: | ---: |
| First partial success | 1/4 | 75% | 10 ms |
| Repeat 1 | 4/4 | 0% | 13 ms |
| Repeat 2 | 4/4 | 0% | 15 ms |

![PC0 ping results showing recovery across three runs](screenshots/pc0-to-laptop0.png)

### Reverse test after the policy change

Laptop0 (192.168.2.10) initiated two successful ping tests to PC0 (192.168.1.5). The first run took 10–23 ms per reply and the second took 10–21 ms.

![Laptop0 received all four replies in each of the last two tests](screenshots/laptop0-to-pc0.png)

## Verification procedure

1. Open **Desktop → Command Prompt** on PC0, Laptop0 and Laptop1. Run `ipconfig` and record each IPv4 address, mask and default gateway.
2. Open **CLI** on each ASA and enter `enable`. Run the checks below and record the initial IPsec counters.
3. From PC0, ping the IPv4 address of Laptop0. Repeat for Laptop1. Record replies and timeouts separately for each destination.
4. Run the two VPN checks again on both firewalls. Compare the counters for the matching peer and subnets with the initial values.

| ASA command | What to look for |
| --- | --- |
| `show interface ip brief` | Inside and outside interface addresses and operational state |
| `show route` | A route toward the remote LAN through the expected interface |
| `show crypto isakmp sa` | An established IKE security association with the opposite ASA for IKEv1 |
| `show crypto ipsec sa` | Local and remote protected networks, peer address and packet counters |

## How to interpret the results

For requests from PC0, look for increasing encapsulation counts on ASA0 and decapsulation counts on ASA1. Replies should increase the counters in the opposite direction. A successful ping demonstrates reachability. The paired counter changes provide evidence that IPsec carried the traffic.

If the first ping times out, repeat it and keep both results. If replies arrive while the relevant counters stay unchanged, check whether the VPN traffic selectors match the two LANs before reporting a successful tunnel test.
