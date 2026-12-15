---
description: "How the Open-Source SR-MPLS Configuration Labs project started, and how to contribute."
---
# About the Project

In April 2026, I ran a hands-on [SR-MPLS workshop](https://blog.ipspace.net/2026/04/sr-mpls-workshop/) at ITNOG10 and later described its scenarios in a [series of blog posts](https://blog.ipspace.net/tag/sr-mpls/#try). Since I'd already done [BGP](https://bgplabs.net/), [IS-IS](https://isis.bgplabs.net/), and [EVPN/VXLAN](https://evpn.bgplabs.net/) labs, SR-MPLS seemed like the obvious next step; welcome to the [Open-Source SR-MPLS Configuration Labs](https://sr-mpls.bgplabs.net/) project.

For the moment, the website contains only pointers to the relevant materials; eventually, I'll turn these topologies into proper lab exercises. Stay tuned ;)

The project uses _[netlab](https://netlab.tools)_[^HT] to set up the labs. You can use [whatever networking devices](https://netlab.tools/module/sr-mpls/#platform-support) you wish to work on, and if they happen to be supported by _netlab_, you'll get lab topology and basic device configuration for each lab set up in seconds[^XR].

You'll find the lab topology files in a [GitHub repository](https://github.com/ipspace/SR-workshop/tree/main).

Finally, complex network technologies tend to be fun[^ON], and there's always another nook to explore. If I missed one, please [open an issue](https://github.com/bgplab/sr-mpls/issues) or a [discussion](https://github.com/bgplab/sr-mpls/discussions), or (even better) become a contributor and submit a PR.

[^HT]: When you happen to have a Hammer of Thor handy, everything looks like a nail waiting to be hit ;)

[^XR]: Unless you love using resource hogs like IOS XR or some Junos variants.

[^ON]: Or not, depending on where you're standing ;)
