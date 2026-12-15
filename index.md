---
title: Labs Overview
description: "Hands-on SR-MPLS lab exercises built with netlab: SR-MPLS with IS-IS and OSPF, dual-stack and multivendor SR-MPLS, and MPLS services over an SR-MPLS core."
---
# Open-Source SR-MPLS Configuration Labs

This series of hands-on labs will help you master Segment Routing with MPLS labels (SR-MPLS) on a [platform of your choice](https://netlab.tools/module/sr-mpls/#platform-support)[^PC], including:

* Arista EOS
* Cisco IOS XE and IOS XR
* FRRouting
* Juniper Junos
* Nokia SR OS and SR Linux

[^PC]: Some assembly required: while some virtual machines or containers are easy to download, you'll have to build a Vagrant box or install a vendor-supplied Vagrant box or Docker container image for most other platforms.

The lab topologies are based on the scenarios from the [SR-MPLS workshop](https://blog.ipspace.net/2026/04/sr-mpls-workshop/) at ITNOG10. For the moment, they're described in ipSpace.net blog posts, and you'll find the corresponding _[netlab](https://netlab.tools/)_ `topology.yml` files in the [SR-MPLS workshop GitHub repository](https://github.com/ipspace/SR-workshop) (read the [usage guidelines](https://github.com/ipspace/SR-workshop/blob/main/docs/use.md) first).

## SR-MPLS Basics {#basic}

These topologies use a simple SR-MPLS network with two PE routers and a P router to explore the SR-MPLS control plane and the resulting MPLS forwarding tables:

* [Hands-On Introduction to SR-MPLS](https://blog.ipspace.net/2026/05/sr-mpls-intro/) ([topology](https://github.com/ipspace/SR-workshop/tree/main/1-intro/2-netlab))
* [Dual-Stack SR-MPLS](https://blog.ipspace.net/2026/05/sr-mpls-dual-stack/) ([topology](https://github.com/ipspace/SR-workshop/tree/main/1-intro/3-ds))
* [SR-MPLS over Unnumbered Interfaces](https://blog.ipspace.net/2026/06/sr-mpls-unnumbered/) ([topology](https://github.com/ipspace/SR-workshop/tree/main/1-intro/4-unnumbered))
* [SR-MPLS with OSPFv2](https://blog.ipspace.net/2026/06/sr-mpls-ospf/) ([topology](https://github.com/ipspace/SR-workshop/tree/main/1-intro/5-ospf))
* [Multivendor SR-MPLS](https://blog.ipspace.net/2026/08/sr-mpls-multivendor/) ([topology](https://github.com/ipspace/SR-workshop/tree/main/1-intro/6-multivendor))

## Services over an SR-MPLS Core {#services}

SR-MPLS is a drop-in replacement for the traditional MPLS control plane. These topologies add hosts attached to the PE routers and use the SR-MPLS core to transport BGP, MPLS/VPN, and EVPN traffic:

* [BGP-Free Core with SR-MPLS](https://blog.ipspace.net/2026/09/sr-mpls-bgp-free/) ([topology](https://github.com/ipspace/SR-workshop/tree/main/2-fun/1-bgp-free))
* [MPLS/VPN with SR-MPLS Core](https://blog.ipspace.net/2026/09/sr-mpls-vpn/) ([topology](https://github.com/ipspace/SR-workshop/tree/main/2-fun/2-mpls-vpn))
* [EVPN with SR-MPLS Core](https://blog.ipspace.net/2026/09/sr-mpls-evpn/) ([topology](https://github.com/ipspace/SR-workshop/tree/main/2-fun/3-evpn))
