# BGP RIB-failure, network backdoor and suppress-inactive

Cisco IOS XE configuration for a company whose two sites are connected by a provider (eBGP) and by a private link (OSPF).

![Topology](images/topology.svg)

The whole solution is two commands:

```
network 10.20.0.0 mask 255.255.255.0 backdoor    ! EDGE-A, same on EDGE-B for 10.10.0.0
bgp suppress-inactive                            ! EDGE-A
```

- **[GUIDE.md](GUIDE.md)**: the context, how to read `r>`, then each command with the tables before and after
- **[configs/](configs/)**: the final configuration of the five routers
- **[topology/](topology/)**: the lab file to import into Cisco Modeling Labs

Tested in Cisco Modeling Labs 2.10 with IOL XE 17.16 routers.
