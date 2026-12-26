# Cisco ASA site-to-site VPN lab

I built a two-site network in Cisco Packet Tracer using two ASA 5505 firewalls. The goal is to carry traffic between PC0 and the two laptops over an IPsec tunnel and verify encryption on both firewalls.

**Lab status** — The topology is documented. Tunnel negotiation, encrypted traffic and end-to-end reachability still need verification. The simulation will be added after a credential review.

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
