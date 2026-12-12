![Awesome Global Anycast Edge Network](./assets/banner.svg)

# 🌐 Awesome Global Anycast Edge Network

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a> <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a> <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>

> **Top Global Anycast Edge Network (Open-Source & Commercial)** 🌟 *Star this repository if you find it useful!* 🌟

A curated directory of **global anycast edge networks**, **open-source BGP routing daemons**, **GeoDNS / GSLB engines**, **self-hosted CDN control planes**, and **DDoS mitigation** tooling. Whether you are evaluating commercial anycast CDN providers or building a private, self-hosted anycast edge network on bare metal or cloud infrastructure, this list covers the core protocols, software, and platforms.

---

## 📑 Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Anycast Edge Platforms](#️-saas--hosted-anycast-edge-platforms)
- [🧰 Open-Source Frameworks & Libraries](#-open-source-frameworks--libraries)
- [🏗️ Open-Source Self-Hosted Platforms](#️-open-source-self-hosted-platforms)
- [🛡️ Related Open-Source Building Blocks](#️-related-open-source-building-blocks)
- [🤝 Contributing](#-contributing)

---

## 📊 Sector Overview & Market Dynamics

The global **Content Delivery Network (CDN)** and **anycast edge networking** market is estimated at roughly **$25–30+ billion** annually and continues to expand alongside edge computing, real-time applications, and automated DDoS mitigation demand. The sector is **moderately concentrated** with strong economies of scale (global PoP footprint, peering, and transit capacity), where hyperscalers and major edge providers (such as Amazon CloudFront, Cloudflare, Akamai, and Fastly) capture a large share of enterprise traffic while specialized regional and open-source/self-hosted solutions compete on latency, cost, and operational control.

---

## ☁️ SaaS / Hosted Anycast Edge Platforms

*Commercial cloud-based anycast edge networks, CDNs, and managed DNS/security platforms, sorted by **Company Size (Revenue / Valuation)** descending.*

| Platform | Company Size (Revenue / Valuation) | Starting Tier Pricing | Free Tier Limit | Key Anycast & Edge Capabilities |
| :--- | :--- | :--- | :--- | :--- |
| **Amazon CloudFront** | AWS ~$184B+ annual run-rate; Amazon $3T+ market cap | **$0.085/GB** pay-as-you-go (NA/EU) | **Always-free:** 1 TB/month data transfer out, 10M HTTP/HTTPS requests, 2M CloudFront Functions invocations | 21 Anycast static IPv4 addresses routing to nearest PoP for enterprise allowlisting & zero-rating |
| **Cloudflare** | ~$2.51B–$2.73B TTM revenue; ~$35B–$45B+ market cap | **$25/month** (Pro), **$200/month** (Business) | **Free-forever:** Unmetered DDoS & static Anycast CDN, Universal SSL, DNS, Workers (100K req/day), R2 (10 GB/mo) | 320+ cities; BGP anycast with ECMP and adaptive routing to nearest healthy data center |
| **Akamai** | ~$4.39B TTM revenue; ~$14B–$16B market cap | Custom enterprise CDN contracts (Akamai Cloud VPS from **$5/month**) | Limited-time trials for Ion CDN & App/API Protector; freemium Page Integrity basic tier | Global anycast routing with Edge IP Binding and fixed IP ranges for enterprise |
| **Imperva (Thales)** | ~$500M+ revenue; acquired by Thales for **$3.6B** | Pro/Business from **~$50–$200+/month** (enterprise custom) | **30-day** evaluation trial for WAAP & DDoS protection (no permanent free tier) | Regional anycast with country/continent partitioning for DNS, DDoS, and app delivery |
| **Fastly** | ~$738M TTM revenue; ~$1.5B–$2.9B market cap | Pay-as-you-go (**$0** base fee; bandwidth from **$0.12/GB** NA/EU) | **Free Developer Account** with monthly network & compute allowances (credit card required) | Individual Provider Anycast optimizing routing per ISP via real-time RTT measurements |
| **Edgio** | ~$350M–$400M historical revenue (Chapter 11 / assets sold) | Custom enterprise contracts (historically **~$0.04/GB** initial tier) | No permanent free tier; historically enterprise POC/trial only | Regional IP anycast partitioning sites/clients along continent or country borders |
| **Gcore** | **$80M+** annual revenue (privately held) | Pay-as-you-go (**$0** monthly base fee) | **Free-forever:** 1 TB/month CDN traffic, 10,000 image optimizations, free Managed DNS | Anycast IPs routing to nearest PoP for inline DDoS filtering via Edge Proxy |
| **Bunny.net** | ~$9M–$13M est. revenue ($6M Series A, private) | **$1/month** minimum (**$0.01/GB** Standard NA/EU; **$0.005/GB** Volume) | **14-day** free trial for CDN + **free-forever** Bunny DNS tier | Anycast endpoints for Magic Containers with direct nearest-node routing |
| **NS1 (IBM NS1 Connect)** | IBM subsidiary (acquired 2023; standalone undisclosed) | Essentials from **~$99–$108/month** | **Free Developer Account** for authoritative DNS with full API access (query-capped) | Global anycast DNS across 26+ PoPs on six continents with real-time traffic steering |
| **Subspace** | Private / undisclosed venture metrics | Usage-based real-time network & WebRTC pricing | **Free starting developer tier** with full API access for voice/video/gaming prototypes | 100+ PoPs with AI-driven anycast routing ("weather-mapping") and inline DDoS protection |

---

## 🧰 Open-Source Frameworks & Libraries

*BGP routing daemons, GeoDNS servers, and GSLB plugins for building anycast edge infrastructure, sorted by **GitHub Stars** descending.*

- **CoreDNS** [![GitHub stars](https://img.shields.io/github/stars/coredns/coredns?style=social&color=white)](https://github.com/coredns/coredns/stargazers) – CNCF graduated DNS server written in Go with a flexible plugin chain, widely used for service discovery, authoritative DNS, and GSLB extensions.
- **PowerDNS (geoip backend)** [![GitHub stars](https://img.shields.io/github/stars/PowerDNS/pdns?style=social&color=white)](https://github.com/PowerDNS/pdns/stargazers) – Open-source authoritative DNS server with a `geoip` backend plugin that performs geolocation-based routing, forming the "routing brain" of a private CDN.
- **FRRouting (FRR)** [![GitHub stars](https://img.shields.io/github/stars/FRRouting/frr?style=social&color=white)](https://github.com/FRRouting/frr/stargazers) – Full-featured open-source IP routing protocol suite (BGP, OSPF, IS-IS, BFD) for Linux/Unix platforms, commonly used for anycast prefix advertisement and spine-leaf/edge routing.
- **GoBGP** [![GitHub stars](https://img.shields.io/github/stars/osrg/gobgp?style=social&color=white)](https://github.com/osrg/gobgp/stargazers) – Open-source BGP implementation written in Go, designed for programmatic route injection, gRPC control, and integration with cloud-native edge networks.
- **ExaBGP** [![GitHub stars](https://img.shields.io/github/stars/Exa-Networks/exabgp?style=social&color=white)](https://github.com/Exa-Networks/exabgp/stargazers) – Flexible BGP route announcement tool written in Python, widely used for anycast service IP advertisement and health-check-driven route withdrawal.
- **K8gb (Kubernetes Global Balancer)** [![GitHub stars](https://img.shields.io/github/stars/k8gb-io/k8gb?style=social&color=white)](https://github.com/k8gb-io/k8gb/stargazers) – CNCF incubating project for cloud-native GSLB using CoreDNS and ExternalDNS for global traffic management and failover across Kubernetes clusters.
- **Knot DNS** [![GitHub stars](https://img.shields.io/github/stars/CZ-NIC/knot?style=social&color=white)](https://github.com/CZ-NIC/knot/stargazers) – High-performance authoritative-only DNS server by CZ.NIC with GeoIP/EDNS Client Subnet support, commonly deployed on anycast DNS constellations.
- **CoreDNS-GSLB** [![GitHub stars](https://img.shields.io/github/stars/dmachard/coredns-gslb?style=social&color=white)](https://github.com/dmachard/coredns-gslb/stargazers) – CoreDNS plugin providing Global Server Load Balancing with HTTP/TCP/ICMP/gRPC/Lua health checks, MaxMind GeoIP routing, and Prometheus metrics for VMs and bare metal.
- **BIRD (BIRD Internet Routing Daemon)** *(GitLab: `gitlab.nic.cz/labs/bird`)* – The de facto open-source routing daemon for anycast deployments, supporting BGP and BFD for fast failover; used by Wikimedia and countless self-hosted anycast setups.
- **gdnsd** *(Authoritative GeoIP DNS)* – Authoritative-only, GeoIP-aware DNS server written in C (GPLv3) providing geographic balancing, redirection, and service-state-conscious failover.
- **BCG (BIRD Configuration Generator)** – Go utility that reads YAML/TOML/JSON and outputs BIRD configs with RPKI, IRR, and max-prefix filters pulled from PeeringDB.

---

## 🏗️ Open-Source Self-Hosted Platforms

*Complete or near-complete platforms designed to be self-hosted as alternatives to commercial anycast edge infrastructure, sorted by **GitHub Stars** descending.*

- **EdgeFabric** [![GitHub stars](https://img.shields.io/github/stars/jmcleod/edgefabric?style=social&color=white)](https://github.com/jmcleod/edgefabric/stargazers) – Distributed edge networking platform in Go that orchestrates a global fleet of nodes to deliver **anycast IP services, authoritative DNS, CDN, and edge-to-private-network routing** from a single control plane.
- **Luna Edge** [![GitHub stars](https://img.shields.io/github/stars/jabberwocky238/luna-edge?style=social&color=white)](https://github.com/jabberwocky238/luna-edge/stargazers) – Edge infrastructure control plane (GPL-3.0) treating edge delivery as a state propagation problem, streaming authoritative DNS, HTTP/TLS routing, and certificate state to edge runtimes.
- **Makiatto** *(crates.io: `makiatto-cli`)* – Self-organizing global CDN in Rust; deploy one binary per Linux server to auto-discover nodes, form a WireGuard mesh, run embedded GeoDNS, and coordinate geographic routing with automatic SSL.

---

## 🛡️ Related Open-Source Building Blocks

*Tools that address specific components of an anycast edge network—DDoS mitigation, BGP monitoring, health checking, or deception proxies—sorted by **GitHub Stars** descending.*

- **FastNetMon Community** [![GitHub stars](https://img.shields.io/github/stars/pavel-odintsov/fastnetmon?style=social&color=white)](https://github.com/pavel-odintsov/fastnetmon/stargazers) – High-performance open-source DDoS detector (sFlow/NetFlow/IPFIX/mirror) that pairs with BGP/FlowSpec or FastACL to form an automated DDoS scrubbing pipeline.
- **BGPalerter** [![GitHub stars](https://img.shields.io/github/stars/nttgin/BGPalerter?style=social&color=white)](https://github.com/nttgin/BGPalerter/stargazers) – Self-configuring BGP monitoring and alerting tool by NTT that detects prefix hijacks, RPKI invalid announcements, and visibility loss in real time.
- **Net Ward** [![GitHub stars](https://img.shields.io/github/stars/Dragon-Lady/netward-standalone?style=social&color=white)](https://github.com/Dragon-Lady/netward-standalone/stargazers) – User-space deception layer reverse proxy (Apache-2.0) that deflects DDoS and bot probes with harmless mirror responses as an application-layer complement to anycast DDoS absorption.
- **anycast-healthchecker** *(Wikimedia)* – Daemon that monitors local anycast services and withdraws BGP route advertisements via BIRD when a service fails, providing sub-second failover for anycast VIPs.

---

## 🤝 Contributing

Contributions are welcome! If you know of an open-source anycast routing tool, GeoDNS engine, edge control plane, or DDoS mitigation component that should be included, please open a pull request.

**Guidelines:**
- ✅ Open-source tools are prioritized.
- 🔗 Include a brief description, repository link, and GitHub stars badge.
- 🛠️ Ensure the tool is actively maintained or has meaningful working code.
- 🌱 For early-stage projects, note the maturity level.

---

## ⭐ Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Global-Anycast-Edge-Network&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Global-Anycast-Edge-Network&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Global Anycast Edge Network**! If this directory helped you discover anycast routing tools, GeoDNS engines, or edge platforms, please consider giving it a ⭐ **star**, 🍴 **forking** it, or **sharing** it with your network.

☕ Want to support ongoing curation and open-source work? [Buy me a coffee via GitHub Sponsors](https://github.com/sponsors/ishandutta2007).
