# Awesome-Global-Anycast-Edge-Network

# Awesome-Global-Anycast-Edge-Network
> Top Global Anycast Edge Network (Opensource) 🌟 Star if you like it! 🌟

A curated list of leading commercial anycast edge networks and the open-source software, protocols, and building blocks that enable self-hosted, anycast-based global traffic distribution. The primary focus is on **open-source** routing daemons, GeoDNS engines, edge control planes, and DDoS mitigation tooling that can be assembled into a private anycast edge network.

## Contents
- [SaaS / Hosted Platforms](#saas--hosted-platforms)
- [Open-Source Frameworks & Libraries](#open-source-frameworks--libraries)
- [Open-Source Self-Hosted Platforms](#open-source-self-hosted-platforms)
- [Related Open-Source Building Blocks](#related-open-source-building-blocks)
- [Contributing](#contributing)

---

## SaaS / Hosted Platforms

*Commercial cloud-based anycast edge networks and content delivery platforms.*

- **Cloudflare Global Anycast Network** – One of the largest anycast networks, spanning 320+ cities. Advertises the same IP prefixes globally via BGP, using ECMP and adaptive routing to direct traffic to the nearest healthy data center [citation:3].
- **Fastly** – Edge cloud platform using anycast as its foundation, with an advanced "Individual Provider Anycast" approach that optimizes routing per ISP based on real-time round-trip time measurements [citation:4].
- **Akamai** – Global content delivery and edge security platform. Uses anycast routing combined with proprietary mapping schemes (Edge IP Binding) to direct clients to optimal edge servers while supporting fixed IP ranges for enterprise customers [citation:5].
- **Amazon CloudFront** – AWS content delivery network. Offers Anycast static IPs (21 IPv4 addresses) that route to the nearest CloudFront point of presence, primarily for zero-rating partnerships and enterprise firewall whitelisting [citation:6].
- **Edgio** – Edge network and CDN platform. Research indicates Edgio deploys regional IP anycast, partitioning sites and clients along continent or country borders to reduce latency compared to global anycast [citation:7].
- **Bunny.net** – Content delivery and edge platform. Offers anycast endpoints for Magic Containers, mapping containers to anycast IPs for direct nearest-node routing (without built-in DDoS protection on the anycast path) [citation:8].
- **Imperva** – Cybersecurity platform with a globally distributed anycast network used for DNS protection, DDoS mitigation, and application delivery. Research notes Imperva deploys regional anycast with country/continent partitioning [citation:7][citation:9].
- **NS1 (IBM NS1 Connect)** – Enterprise DNS and traffic management platform built on a global anycast network with 26+ points of presence across six continents, offering real-time traffic steering and failover [citation:10].
- **Subspace** – Dedicated global network with 100+ PoPs and proprietary AI-driven anycast routing ("weather-mapping") designed for real-time applications like WebRTC, with always-on inline DDoS protection [citation:11].
- **Gcore** – Edge network and cloud provider. Uses anycast IP addresses to route traffic to the nearest PoP for DDoS filtering via Edge Proxy, then forwards clean traffic to origin servers [citation:12].

---

## Open-Source Frameworks & Libraries

*Libraries, daemons, and plugins that provide the primitives for building anycast routing, GeoDNS steering, and global server load balancing.*

- **BIRD (BIRD Internet Routing Daemon)** – The de facto open-source routing daemon for anycast deployments. Advertises anycast prefixes via BGP, supports BFD for fast failover, and is used by Wikimedia, Cloudflare-adjacent projects, and countless self-hosted anycast setups [citation:2][citation:25].  
  `https://gitlab.nic.cz/labs/bird`

- **ExaBGP** – A flexible BGP route announcement tool written in Python, widely used for anycast service IP advertisement. Enables scripts to announce/withdraw routes based on health checks, ideal for building anycast CDN edge nodes on commodity servers [citation:21].  
  `https://github.com/Exa-Networks/exabgp`

- **gdnsd** – Authoritative-only, GeoIP-aware DNS server written in C. Provides geographic balancing, redirection, and service-state-conscious failover via plugins. GPLv3 licensed. A practical building block for self-hosted GSLB using GeoIP2 databases [citation:18][citation:24].  
  `https://github.com/blblack/gdnsd`

- **PowerDNS (geoip backend)** – Open-source authoritative DNS server with a `geoip` backend plugin that performs geolocation-based routing. Returns different PoP IPs based on client continent/country, forming the "routing brain" of a private CDN [citation:14][citation:30].  
  `https://github.com/PowerDNS/pdns`

- **CoreDNS-GSLB** – A CoreDNS plugin providing Global Server Load Balancing with health monitoring (HTTP/TCP/ICMP/gRPC/Lua), GeoIP-based routing (MaxMind), failover, weighted/round-robin selection, and Prometheus metrics. Designed for non-Kubernetes infrastructures (VMs, bare metal, hybrid) [citation:22][citation:28].  
  `https://github.com/dmachard/coredns-gslb`

- **K8gb (Kubernetes Global Balancer)** – CNCF incubating project for cloud-native GSLB. Uses CoreDNS and ExternalDNS to provide DNS-based global traffic management and automatic failover across multiple Kubernetes clusters and regions [citation:16].  
  `https://github.com/k8gb-io/k8gb`

- **BCG (BIRD Configuration Generator)** – A Go utility that reads a simple config file (YAML/TOML/JSON) and outputs BIRD configuration files with RPKI, IRR, and max-prefix filters pulled automatically from PeeringDB. Built by an anycast CDN author to automate BGP config across PoPs [citation:2].  
  *(Search GitHub for "BCG BIRD Configuration Generator" by the APNIC blog author)*

---

## Open-Source Self-Hosted Platforms

*Complete or near-complete platforms designed to be self-hosted as alternatives to commercial anycast edge infrastructure.*

- **EdgeFabric** – A distributed edge networking platform that orchestrates a global fleet of nodes to deliver **anycast IP services, authoritative DNS, CDN, and edge-to-private-network routing** from a single control plane. Go-based, early-stage but directly targets the anycast edge use case [citation:1][citation:13].  
  `https://github.com/jmcleod/edgefabric`

- **Luna Edge** – An edge infrastructure control plane treating edge delivery as a state propagation problem. Manages authoritative DNS state, HTTP routing/TLS entry, certificate issuance, and Kubernetes-derived intent, streamed from master to slave runtimes for local traffic serving. GPL-3.0 licensed [citation:17].  
  `https://github.com/jabberwocky238/luna-edge`

- **Makiatto** – A self-organizing global CDN in Rust. Deploy one binary per Linux server; nodes auto-discover, form a WireGuard mesh, run embedded GeoDNS, and coordinate geographic routing with automatic SSL and content sync. No external load balancers or orchestration required [citation:29].  
  `https://github.com/makiatto/makiatto` (or search crates.io `makiatto-cli`)

---

## Related Open-Source Building Blocks

*Tools that address specific components of an anycast edge network—DDoS mitigation, health checking, or route management—without being full platforms.*

- **anycast-healthchecker** – A daemon (used by Wikimedia) that monitors local anycast services and withdraws BGP route advertisements via BIRD when a service fails. Provides sub-second failover for anycast VIPs .  
  *(Search GitHub for "anycast-healthchecker" by Wikimedia or community forks)*

- **FastNetMon Community + FastACL Community** – Open-source DDoS detection (FastNetMon) and high-performance inline filtering (FastACL, an FD.io VPP plugin) that together form an open DDoS scrubbing pipeline on commodity hardware. FastACL supports FlowSpec-style filtering at hundreds of Gbps [citation:26].  
  `https://github.com/pavel-odintsov/fastnetmon`  
  `https://github.com/Pavel-odintsov/fastacl` (FastACL)

- **Net Ward** – A user-space deception layer reverse proxy that deflects DDoS and bot probes with harmless mirror responses. Apache-2.0 licensed. Useful as an application-layer complement to network-layer anycast DDoS absorption [citation:20].  
  `https://github.com/Dragon-Lady/netward-standalone`

---

## Contributing

Contributions are welcome! If you know of an open-source anycast routing tool, GeoDNS engine, edge control plane, or DDoS mitigation component that should be included, please open a pull request.

**Guidelines:**
- Open-source tools are prioritized.
- Include a brief description and the repository link.
- Ensure the tool is actively maintained or has meaningful working code.
- For early-stage projects, note the maturity level.

---

🌟 **Star this repo if you find it useful!** 🌟
