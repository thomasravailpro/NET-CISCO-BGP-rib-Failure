# Guide: BGP RIB-failure, and how to use it on purpose

- [Context](#context)
- [Reading a RIB-failure](#1-rib-failure-the-best-bgp-route-is-not-in-the-routing-table)
- [network backdoor](#2-network-backdoor-let-the-igp-win-for-one-network)
- [bgp suppress-inactive](#3-bgp-suppress-inactive-advertise-only-what-the-router-uses)
- [Other commands](#other-commands)
- [Summary](#summary)
- [Load and verify](#load-and-verify)

## Context

A company has two sites. They are connected by a provider, over eBGP, and by a private link that runs OSPF. The goals are:

- Traffic between the sites uses the private link. The provider takes over if the link fails.
- While it works, the private link carries only the traffic between the two sites.

A partner company connects to both EDGE-A and the provider. It always prefers EDGE-A when EDGE-A offers a route.

![Topology](images/topology.svg)

| Router | Role | AS | Router ID | Network |
| --- | --- | --- | --- | --- |
| CORE-A | Site A core, iBGP with EDGE-A | 65010 | 2.2.2.2 | 10.10.0.0/24, advertised in BGP by EDGE-A |
| EDGE-A | Site A edge | 65010 | 1.1.1.1 | none of its own |
| EDGE-B | Site B | 65020 | 10.255.0.20 | 10.20.0.0/24 |
| PROVIDER | Provider, hosts a service | 65000 | 10.255.0.40 | 10.40.0.0/24 |
| PARTNER | Partner company | 65030 | 10.255.0.30 | 10.30.0.0/24 |

The tables below are simplified extracts of `show ip bgp` and `show ip route`.

## 1. RIB-failure: the best BGP route is not in the routing table

In `show ip bgp`, `>` marks the best route **among BGP routes**. The router then compares it with the other sources, and the lowest administrative distance wins:

| Source | Distance |
| --- | --- |
| Connected | 0 |
| Static | 1 |
| eBGP | 20 |
| OSPF | 110 |
| iBGP | 200 |

When BGP loses, the line shows `r>`. By default, IOS still advertises that route to its BGP neighbors.

**A harmful case.** EDGE-A had an old static route, left over from a DDoS attack:

```
ip route 10.40.0.0 255.255.255.0 Null0
```

| 10.40.0.0/24 | BGP on EDGE-A | EDGE-A routing table | BGP on CORE-A | Ping from CORE-A |
| --- | --- | --- | --- | --- |
| Before | `r>` | static, Null0 | `*>i` | 0 of 5 |
| After `no ip route` | `*>` | BGP `[20/0]` via 172.16.1.1 | `*>i` | 5 of 5 |

EDGE-A attracted the traffic with a valid BGP route, then dropped it. Nothing looked wrong on CORE-A: the `r>` was visible only on the router that dropped the packets. The final configuration does not contain this static route.

**A harmless case.** CORE-A keeps an `r>` for 10.10.0.0/24. It is its own LAN, which it receives back from EDGE-A. The connected route wins, as it should.

**How to decide.** Run `show ip bgp rib-failure`, then `show ip route <network>`. A RIB-failure is a problem only if the winning route sends the traffic to the wrong place, or if the router advertises a path it does not use.

## 2. network backdoor: let the IGP win for one network

```
! EDGE-A
router bgp 65010
 network 10.20.0.0 mask 255.255.255.0 backdoor

! EDGE-B
router bgp 65020
 network 10.10.0.0 mask 255.255.255.0 backdoor
```

**Problem.** Each edge router learns the other site's network from eBGP (20) and from OSPF (110). eBGP wins, so the private link stays empty.

**Effect.** The distance of this eBGP route goes from 20 to 200. OSPF wins, and BGP stays ready as a backup.

| 10.20.0.0/24 | BGP on EDGE-A | EDGE-A routing table | Traceroute from CORE-A |
| --- | --- | --- | --- |
| Before | `*>` | BGP `[20/0]` via 172.16.1.1 | EDGE-A, PROVIDER, EDGE-B |
| After | `r>` | OSPF `[110/11]` via 10.0.12.2 | EDGE-A, EDGE-B |
| Private link down | `*>` | BGP `[200/0]` via 172.16.1.1 | EDGE-A, PROVIDER, EDGE-B |

Here the `r>` is the intended result. The command names the **remote** network, and it is needed on both sides, otherwise the return traffic still crosses the provider. Unlike the `distance` command, it changes nothing for the other routes.

## 3. bgp suppress-inactive: advertise only what the router uses

On EDGE-A:

```
router bgp 65010
 bgp suppress-inactive
```

**Problem.** EDGE-A still advertises 10.20.0.0/24 to PARTNER with the path `65010 65000 65020`, although it now reaches site B over the private link. PARTNER prefers EDGE-A, so its traffic to site B enters the private link.

**Effect.** EDGE-A no longer advertises a BGP route that is not in its routing table. PARTNER falls back to its own route through PROVIDER.

| 10.20.0.0/24 | Advertised by EDGE-A | Best path on PARTNER | Traceroute from PARTNER |
| --- | --- | --- | --- |
| Before | yes | `65010 65000 65020` | EDGE-A, EDGE-B |
| After | no | `65000 65020` | PROVIDER, EDGE-B |
| Private link down | yes | `65010 65000 65020` | EDGE-A, PROVIDER, EDGE-B |

A route filter would block the route permanently. This command follows the real state of the router: when the private link fails, the BGP route becomes active and the advertisement returns.

It applies to the whole BGP process, iBGP included: CORE-A no longer receives 10.20.0.0/24 in BGP, and reaches it through OSPF.

Once the command is active, `show ip bgp rib-failure` fills its last column:

```
EDGE-A# show ip bgp rib-failure
  Network            Next Hop                      RIB-failure   RIB-NH Matches
10.20.0.0/24       172.16.1.1          Higher admin distance               No
```

`No` means that the BGP next hop differs from the one in the routing table.

## Other commands

| Command | Where | Purpose |
| --- | --- | --- |
| `neighbor 2.2.2.2 next-hop-self` | EDGE-A | Lets CORE-A reach the next hop of the eBGP routes. |
| `ip ospf network point-to-point` | Loopback1 on CORE-A and EDGE-B | Makes OSPF advertise the LAN as a /24 instead of a /32. A /32 would be more specific than the BGP route and would hide the problem that `backdoor` solves. |
| `route-map FROM-EDGE-A in` | PARTNER | Sets local preference 200 on routes from EDGE-A, so PARTNER prefers them. |

## Summary

| Command | Where | Effect |
| --- | --- | --- |
| `network ... backdoor` | EDGE-A and EDGE-B, for the remote LAN | Raises one eBGP route to distance 200, so the IGP wins |
| `bgp suppress-inactive` | EDGE-A | Stops advertising BGP routes that are not in the routing table |

The two work together: `backdoor` creates a RIB-failure on purpose, and `suppress-inactive` keeps that inactive route from being advertised.

## Load and verify

In Cisco Modeling Labs, import `topology/bgp-rib-failure.yaml`: it contains the five routers with their final configuration.

On other routers, paste each file from `configs/` in configuration mode on a blank router. The files contain the lines this lab needs, without the IOS XE defaults. The topology uses interfaces Ethernet0/0 to 0/3; adapt their names to your platform.

Once BGP has converged:

```
EDGE-A# show ip bgp
     Network          Next Hop            Path
 *>  10.10.0.0/24     10.0.11.2           i
 r>  10.20.0.0/24     172.16.1.1          65000 65020 i
 *>  10.30.0.0/24     172.16.13.2         65030 i
 *>  10.40.0.0/24     172.16.1.1          65000 i

PARTNER# show ip bgp
     Network          Next Hop            Path
 *>  10.10.0.0/24     172.16.13.1         65010 i
 *>  10.20.0.0/24     172.16.3.1          65000 65020 i
 *>  10.30.0.0/24     0.0.0.0             i
 *>  10.40.0.0/24     172.16.13.1         65010 65000 i
```

Only the best paths are shown.

Useful checks:

```
CORE-A#  traceroute 10.20.0.1 source Loopback1 numeric
EDGE-B#  traceroute 10.10.0.1 source Loopback1 numeric
PARTNER# traceroute 10.20.0.1 source Loopback1 numeric
EDGE-A#  show ip bgp neighbors 172.16.13.2 advertised-routes
```

The first two must cross 10.0.12.0/30, the third must go through 172.16.3.1, and EDGE-A must not advertise 10.20.0.0/24.

To test the backup, shut down Ethernet0/2 on EDGE-A and wait about 45 seconds.
