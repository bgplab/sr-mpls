# Open-Source SR-MPLS Configuration Labs

This repository will contain _netlab_ topology files for a series of hands-on labs that will help you master Segment Routing with MPLS labels (SR-MPLS) on a platform of your choice[^PC].

You can run them on [your laptop](https://netlab.tools/install/ubuntu-vm/) (including [Apple silicon](https://blog.ipspace.net/2024/03/netlab-bgp-apple-silicon.html)), on a [local server](https://netlab.tools/install/ubuntu/), or in the [cloud](https://netlab.tools/install/cloud/).

This website is based on the scenarios from the [ITNOG10 SR-MPLS workshop](https://blog.ipspace.net/2026/04/sr-mpls-workshop/). For the moment, they're described in [ipSpace.net blog posts](https://blog.ipspace.net/tag/sr-mpls/#try), and their lab topologies are in the [SR-MPLS workshop repository](https://github.com/ipspace/SR-workshop):

**SR-MPLS Basics**

* [Hands-On Introduction to SR-MPLS](https://blog.ipspace.net/2026/05/sr-mpls-intro/) ([topology](https://github.com/ipspace/SR-workshop/tree/main/1-intro/2-netlab))
* [Dual-Stack SR-MPLS](https://blog.ipspace.net/2026/05/sr-mpls-dual-stack/) ([topology](https://github.com/ipspace/SR-workshop/tree/main/1-intro/3-ds))
* [SR-MPLS over Unnumbered Interfaces](https://blog.ipspace.net/2026/06/sr-mpls-unnumbered/) ([topology](https://github.com/ipspace/SR-workshop/tree/main/1-intro/4-unnumbered))
* [SR-MPLS with OSPFv2](https://blog.ipspace.net/2026/06/sr-mpls-ospf/) ([topology](https://github.com/ipspace/SR-workshop/tree/main/1-intro/5-ospf))
* [Multivendor SR-MPLS](https://blog.ipspace.net/2026/08/sr-mpls-multivendor/) ([topology](https://github.com/ipspace/SR-workshop/tree/main/1-intro/6-multivendor))

**Services over an SR-MPLS Core**

* [BGP-Free Core with SR-MPLS](https://blog.ipspace.net/2026/09/sr-mpls-bgp-free/) ([topology](https://github.com/ipspace/SR-workshop/tree/main/2-fun/1-bgp-free))
* [MPLS/VPN with SR-MPLS Core](https://blog.ipspace.net/2026/09/sr-mpls-vpn/) ([topology](https://github.com/ipspace/SR-workshop/tree/main/2-fun/2-mpls-vpn))
* [EVPN with SR-MPLS Core](https://blog.ipspace.net/2026/09/sr-mpls-evpn/) ([topology](https://github.com/ipspace/SR-workshop/tree/main/2-fun/3-evpn))

See [lab documentation](https://sr-mpls.bgplabs.net/) for more details.

[^PC]: Some assembly required: while the Arista cEOS container is easy to download, you might have to build a Vagrant box or a Docker container image for your platform.
