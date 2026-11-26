# 6WIND Turbo Router: What It Costs, Which License You Need, and Can It Replace a Hardware Border Router? (Specs, Per-Core Performance, IPsec and CG-NAT Licensing)

6WIND Turbo Router is a software router that runs on commercial x86 servers, either directly on bare metal or as a virtual machine, and 6WIND's published figures are 16 Mpps of IP forwarding per core with linear scaling, more than 1 million routes, and support for BGP, OSPF, IPsec and CG-NAT. Two things decide the budget, and neither is spelled out in one place. IPsec and CG-NAT are separate application licenses on top of the base network license, and 6WIND publishes no price list. The one public number is a **$2,950 MSRP for the 10G perpetual network license**, announced in May 2020.

Everything below is drawn from 6WIND's own documentation and release material: the capacity tiers and part numbers, what 16 Mpps per core does and does not tell you, the three features still marked beta, the 8GB RAM threshold that unlocks the documented capacity, and the CPU list that stops at Skylake.

> **Suits you if** you are replacing a hardware border router, VPN concentrator or CG-NAT box, you need full internet routing tables with per-core forwarding in the tens of Mpps, and your procurement can run a quote rather than a credit card.
>
> **Doesn't suit you if** you need static routes, a NAT rule and nothing else (a free router distribution covers that on the same hardware), or your process requires published list pricing before an RFQ can be raised.
>
> 👉 [Check current Turbo Router licensing and capacity options](https://sixtynet.net/aff.php?aff=39)

## What a Turbo Router license actually contains

6WIND licenses by function and by capacity. The base **Turbo Router Network License** covers the IP routing feature set: IPv4 and IPv6, BGP and BGP4+, OSPFv2 and OSPFv3, RIP and RIPng, static routes with path monitoring, ECMP, PBR, BFD, VRF, NAT, QoS, ACLs, and the full management stack (CLI, NETCONF/YANG, SNMP, sFlow, telemetry, RBAC with TACACS, syslog, LLDP). Throughput is licensed in steps, so a 1G key and a 100G key run the same software image.

IPsec and CG-NAT sit outside that base. The documentation footnotes are explicit: IPsec features "require a Turbo IPsec Application License" and CG-NAT features "require a Turbo CG-NAT Application License". A quote that covers only the network license will not light up IPsec tunnels or carrier-grade NAT, and the capacity figures attached to those features (100,000 tunnels, 4M CG-NAT conntracks) only apply once the matching license is in place.

Licensing runs through an online system that 6WIND describes as offering "flexible feature and capacity enablement". Capacity can be added after deployment without a reinstall, which is the practical argument for starting at 10G and growing rather than over-buying on day one.

## Capacity tiers, part numbers and the one published price

The datasheet lists seven perpetual part numbers covering 1G to 100G. The May 2020 release announcement adds a 200G network license tier but no part number for it, so treat that tier as something to confirm rather than something to order by SKU.

| Throughput tier | Part number | Public price | Notes | Where to buy |
| --- | --- | --- | --- | --- |
| 1G | 6SS-TR-1-Perp-Intel | Quote-based | Entry tier, perpetual | [Request a quote](https://sixtynet.net/aff.php?aff=39) |
| 2G | 6SS-TR-2-Perp-Intel | Quote-based | Perpetual | [Request pricing](https://sixtynet.net/aff.php?aff=39) |
| 5G | 6SS-TR-5-Perp-Intel | Quote-based | Perpetual | [Request pricing](https://sixtynet.net/aff.php?aff=39) |
| 10G | 6SS-TR-10-Perp-Intel | **$2,950 MSRP** (May 2020) | The only publicly priced tier | [Request pricing](https://sixtynet.net/aff.php?aff=39) |
| 25G | 6SS-TR-25-Perp-Intel | Quote-based | Perpetual | [Request pricing](https://sixtynet.net/aff.php?aff=39) |
| 40G | 6SS-TR-40-Perp-Intel | Quote-based | Perpetual | [Request pricing](https://sixtynet.net/aff.php?aff=39) |
| 100G | 6SS-TR-100-Perp-Intel | Quote-based | Perpetual | [Request pricing](https://sixtynet.net/aff.php?aff=39) |
| 200G | Not published in the reviewed datasheet | Quote-based | Listed as a license tier in the 2020 announcement | [Request pricing](https://sixtynet.net/aff.php?aff=39) |

Two caveats on that table. The $2,950 figure comes from a May 2020 press release and describes an MSRP, not a street price, so it is a reference point for budgeting rather than a current quotation. And every other row is genuinely unknown publicly: no currency, no term length beyond "perpetual" in the part number, no renewal price, no discount structure. Anyone quoting you a 40G or 100G number pulled it from a reseller, not from a price list.

👉 [Request pricing for the throughput tier you need](https://sixtynet.net/aff.php?aff=39)

## IPsec and CG-NAT: separate licenses, tiered by tunnels and connections

The 2020 release announcement set out how the application licenses are tiered. These are vendor figures, and the per-core throughput numbers come from 6WIND's own testing rather than independent benchmarks.

**Turbo IPsec Application License** comes in tunnel-count steps of 1K, 2K, 5K, 10K, 25K and 50K. 6WIND quotes 18 Gbps of IPsec per server processor core. High availability covers VRRP plus IKE/IPsec tunnel synchronisation, and dynamic SVTIs let IKE create secure virtual tunnel interfaces automatically. Supported cipher and hash options in the 3.0 documentation run from 3DES and AES-CBC/GCM (128/192/256) through SHA-1, SHA-2 and AES-XCBC, with AES-NI and QAT hardware acceleration, IKEv1 and IKEv2, X509 or pre-shared keys, and MOBIKE.

**Turbo CG-NAT Application License** comes in simultaneous-connection steps of 1M, 2M, 5M, 10M, 20M and 30M. 6WIND's published scaling is 30 million connections per 32GB of RAM, 200,000 connections per core and 10 Gbps per core. The feature list includes NAT44, Port Block Allocation, per-user and per-CPE session limits, paired IP pooling, hairpinning, endpoint-independent and address-dependent mapping, and ALGs for ICMP, FTP, TFTP, RTSP, PPTP, SIP and H323.

The documentation adds a note worth repeating: some CG-NAT capacity numbers are empirical and "may have to be tuned according to your use case". If you are sizing for millions of subscribers, plan for tuning rather than trusting a datasheet row.

👉 [See the IPsec and CG-NAT license options](https://sixtynet.net/aff.php?aff=39)

## Reading the 16 Mpps per core figure

16 Mpps is IP forwarding, layer 3, one core of data plane. It scales linearly with the number of cores you give the data plane, and the datasheet publishes the expected layer 3 forwarding performance per vCPU count:

| vCPUs | Expected layer 3 forwarding |
| --- | --- |
| 1 | 16 Mpps |
| 2 | 32 Mpps |
| 4 | 64 Mpps |
| 8 | 128 Mpps |
| 16 | 256 Mpps |
| 20 | 320 Mpps |

Three things to keep straight when you compare that against hardware routers.

The test platform was an Intel Xeon Gold 6152 at 2.1GHz, and the tests were run by 6WIND in a controlled environment. Internal testing cited in the datasheet claims linear scaling from 16 Mpps to over 300 Mpps per added core. These are vendor figures, and no third-party benchmark contradicts or confirms them in the material reviewed here.

Mpps and Gbps are different units and cannot be swapped. The 2020 release pairs 16 Mpps with 20 Gbps per core; the 2020 product page describes total routing performance scaling "from 1G to over 200G" with multiple full routes. A 100G license does not mean 100 Mpps, and a 320 Mpps figure does not mean 320 Gbps.

Older copies of 6WIND's product pages quote 12 Mpps per core. The January 2020 datasheet and the September 2020 product page both say 16, so 16 is the number to plan with unless a current quotation says otherwise.

## What is production-ready, and what is still beta

The 3.0 documentation is the most complete feature reference and the one to trust over the older datasheet, which lists a few items that have since moved. Routing covers BGP, BGP4+, OSPFv2/v3, RIP/RIPng, Cross-VRF, static routes, path monitoring, ECMP, PBR and BFD. Layer 2 and encapsulation covers GRE, VLAN (802.1Q and QinQ), VXLAN, LAG (802.3ad, LACP) and Ethernet bridging. Security covers ACLs, unicast RPF, control plane protection and BGP Flowspec. IP services cover DHCPv4 client, server and relay, DNS client and proxy, and NTP.

Three routing features carry a beta label in the 3.0 documentation: **MPLS LDP, BGP L3VPN and VXLAN EVPN**. If your design depends on any of them, ask for the current status in writing before you commit. The 2020 datasheet also lists ZTP, NHRP, SRv6, multicast, BGP RPKI and container deployment as near-term roadmap items, which means they were not shipping features at that time.

The datasheet mentions Telnet and RIPv1; the 3.0 documentation lists SSHv2 and RIP/RIPng without Telnet. Go with the newer documentation and do not count Telnet as a current capability.

## Deployment: two cores to start, 8GB of RAM for the documented limits

The minimum configuration is genuinely small: 2 CPU cores (at least one for the control plane, which runs Linux and the routing applications, and one or more dedicated to the DPDK-based data plane), 2GB of RAM, and 1GB of storage, with 8GB recommended for holding multiple images, configuration and logs.

The useful threshold is memory, not cores. Turbo Router adjusts its default capabilities to the RAM available, and 6WIND documents a specific set of limits that requires **8GB of RAM**:

| Capability | Documented limit at 8GB RAM |
| --- | --- |
| Virtual routers | 32 |
| Routes | 1,000,000 |
| Neighbors | 100,000 |
| PBR rules | 4,096 |
| Netfilter rules / conntracks | 10,000 / 262,144 |
| VXLAN interfaces | 512 |
| IPsec tunnels (with IPsec license) | 100,000 |
| CG-NAT conntracks, NAT entries | 4M / 4M |
| CG-NAT CPE users / blocks | 20K / 80K |

A 2GB VM installs and runs. It will not hold a million routes or a hundred thousand tunnels. If your design calls for full internet tables, spec 8GB and say so in the quote request, because the memory line item is where a cheap server build quietly fails the requirement.

Hardware support is the other place to check before ordering. The supported processor list runs across Intel Xeon E5 v2, v3 and v4 (Ivy Bridge EP through Broadwell EP), E7 v2, v3 and v4, Xeon Platinum, Gold, Silver and Bronze (Skylake), Atom C3000 (Denverton) and Xeon D. It stops there. Ice Lake, Sapphire Rapids and newer Xeons do not appear in the documentation reviewed, which is not the same as unsupported, but on a 2026 server purchase it is a question to put to 6WIND or a reseller before the hardware arrives.

NICs are documented per driver: Intel 1G 82575, 82576, 82580, I210, I211, I350 and I354 (igb); Intel 10G 82598, 82599, X520 and X540 (ixgbe); Intel 10G and 40G X710, XL710 and XXV710 (i40e); Mellanox ConnectX-4 and ConnectX-5 at 10G, 25G, 40G, 50G and 100G (mlx5); Broadcom NetExtreme E-Series (bnxt).

For virtual deployment there are three paths, and they trade differently. Standard Virtio vNICs are the simplest and slowest. SR-IOV or PCI passthrough bypasses the hypervisor and lifts forwarding performance but gives up hypervisor features. The third option installs 6WIND Virtual Accelerator, hypervisor acceleration software that aims to keep SR-IOV-level throughput while retaining live migration, switching and hardware independence, and the acceleration benefit extends to every VM on the same hypervisor. OpenStack is supported, and the 2.2.22 release notes give a working flavor example of 6GB RAM and 4 vCPUs.

👉 [Confirm Turbo Router support for your server and NICs](https://sixtynet.net/aff.php?aff=39)

## How to read the "more than 50% less CAPEX" claim

6WIND states that Turbo Router on a COTS server costs "more than 50% less than any purpose-built hardware with similar performance characteristics", and that virtualisation lowers CAPEX further by sharing the box with load balancers or firewalls. OPEX savings are attributed to less installation work, fewer spares and faster service commissioning, with a new router in OpenStack being a matter of spinning up a VM.

That is a vendor comparison against dedicated hardware of equivalent performance, and the conditions matter. It assumes you already have or will buy suitable servers, that your team can run Linux and a CLI, and that the 50% compares against hardware at the same forwarding rate rather than the same purchase price. It says nothing about licence renewal, support contracts or the cost of the IPsec and CG-NAT application licenses you may need on top.

## FAQ

**Can Turbo Router run on VMware, KVM and AWS?**
Yes. Bare metal, KVM, VMware and AWS are all documented, along with OpenStack. Container deployment (Kubernetes, Docker) appears in the 2020 datasheet as a near-term roadmap item, so do not plan around it without confirming.

**Does the base license include IPsec?**
No. IPsec requires a Turbo IPsec Application License and CG-NAT requires a Turbo CG-NAT Application License, both priced separately and tiered by tunnel count or connection count.

**How much RAM do I need for a million routes?**
8GB. At 2GB the product installs and runs with reduced default capabilities.

**Can I deploy MPLS LDP, BGP L3VPN or VXLAN EVPN in production?**
The 3.0 documentation marks all three as beta. Get the current status in writing.

**How much does it cost?**
Only one public figure exists: **$2,950 MSRP for the 10G perpetual network license**, from a May 2020 announcement. Every other tier, and every application license, is quote-based. There is no public price list, no published discount, no renewal price and no refund terms in the material reviewed.

**Is there a free trial?**
The May 2020 release announcement included a free Turbo Router 3.0 evaluation download. No trial duration or terms are published in the documentation, so confirm current availability before you plan a proof of concept around it.

## Choosing a tier without a price list

Match the license to the forwarding rate you actually need, not the port speed on the switch. A 10G network license at 16 Mpps per core covers most single-site border routing, and it is the one tier with a public reference price. Going to 25G or 40G buys headroom that only pays off if the traffic profile and core count justify it. Add the IPsec license by tunnel count and the CG-NAT license by concurrent connections, and size the server at 8GB of RAM if you want the documented route and tunnel limits rather than the 2GB defaults.

Two things to settle before you sign: the current product name and version, since documentation also exists under a "Virtual Service Router" title and the material reviewed here dates from 2020 and 2021 and may have been superseded, and the CPU generation support for whatever server you plan to buy. Both are quick questions with a reseller and expensive mistakes without one.

👉 [Request a Turbo Router quote with your throughput, tunnel and connection targets](https://sixtynet.net/aff.php?aff=39)
