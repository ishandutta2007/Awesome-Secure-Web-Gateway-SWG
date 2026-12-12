<div align="center">
  <img src="./assets/banner.svg" alt="Awesome Secure Web Gateway (SWG) Banner" width="100%" />
</div>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Secure-Web-Gateway-SWG/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Secure-Web-Gateway-SWG?style=flat-square" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🛡️ Awesome-Secure-Web-Gateway-SWG

## 🌐 Top Secure Web Gateway (SWG) Ecosystem

**Curated List of SaaS/Enterprise Platforms & Open-Source GitHub Projects**  

*Focused on Forward Web Proxies, SSL/TLS Inspection, URL & Content Filtering, DNS Sinkholing, Malware/ICAP Scanning, Browser Isolation & Zero-Trust SSE*  

**Last updated: December 2026**

This repository tracks notable **SaaS/enterprise platforms** and **open-source projects** for **Secure Web Gateways (SWGs)**. These systems sit between users and the open internet to enforce acceptable-use URL filtering, inspect encrypted HTTPS/TLS traffic, block malware and phishing domains via DNS/proxy policies, enforce Data Loss Prevention (DLP), and provide Remote Browser Isolation (RBI).

**Examples** include Cloudflare Gateway (Cloudflare One), Zscaler Internet Access (ZIA), Cisco Umbrella, Netskope Secure Web Gateway, Palo Alto Prisma Access, Forcepoint SWG, iboss, Menlo Security, Lookout SSE, and Cato Networks (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for enterprise forward HTTP/HTTPS proxies, ICAP content-adaptation & antivirus scanning engines, DNS-level threat filtering servers, Web Application & Egress Firewalls, and containerized Remote Browser Isolation (RBI) tools — ideal for network security architects, sysadmins, DevSecOps engineers, and enterprise IT teams.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🔓 Open-Source GitHub Projects](#-open-source-github-projects)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global Secure Web Gateway (SWG) market is valued at approximately **$10.7 billion to $20.7 billion in 2026** (depending on standalone vs. broader edge-security scope), expanding at a ~17%–23% CAGR driven by hybrid work and SASE/SSE adoption. The sector exhibits **medium-to-high concentration at the top tier**, where a handful of platform leaders (such as Zscaler, Palo Alto Networks, Netskope, and Cisco) capture the majority of large enterprise spend by bundling SWG with CASB and ZTNA, while a **fragmented fringe** of specialized cloud-native, on-device, and regional point-solution vendors competes in niche deployments.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Pricing | Free Tier / Trial Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Cisco Umbrella](https://cisco.com)** | Cloud security platform converging DNS-layer security, full Secure Web Gateway proxy, cloud-delivered firewall, and CASB powered by Cisco Talos threat intelligence. | Starts ~$2.25–$3.71/user/month (DNS Essentials) | 14-day free trial (extendable up to 21–30 days via partners) | ~$465B market cap; ~$63.3B–$66.9B annual revenue |
| **[Palo Alto Networks Prisma Access](https://paloaltonetworks.com)** | Cloud-delivered SASE and Secure Web Gateway uniting URL filtering, inline ML-powered threat prevention, DNS security, and Autonomous Digital Experience Management. | Starts ~$70–$100/user/year (Mobile User Business edition) | No self-serve free tier; sales-led Proof of Concept (PoC) on request | ~$100B+ market cap; ~$11.48B annual revenue (FY26) |
| **[Zscaler Internet Access (ZIA)](https://zscaler.com)** | Cloud-delivered Security Service Edge (SSE) and SWG platform providing inline TLS/SSL inspection, cyberthreat protection, cloud sandbox, CASB, and DLP at global scale. | Starts ~$72–$90/user/year (base SWG) | No self-serve free tier; 14–30 day sales-led Proof of Concept (PoC) | ~$43B–$45B market cap; ~$3.5B annual revenue |
| **[Cloudflare Gateway (Cloudflare One)](https://cloudflare.com)** | Cloud-native Secure Web Gateway and DNS filtering service inspecting HTTP/S traffic, blocking malware/phishing, enforcing DLP, and isolating risky websites across Cloudflare's Anycast edge. | Starts at $7/user/month (Pay-as-you-go) | Free forever for up to 50 users, 3 DNS locations, 24-hour log retention | ~$25B–$35B+ market cap; ~$1.5B+ annual revenue |
| **[Netskope Intelligent SSE (Secure Web Gateway)](https://netskope.com)** | Cloud-native SWG and CASB platform offering deep visibility and granular inline policy control over web traffic, SaaS applications, and generative AI tools. | Starts ~$50/user/year (~$5/user/month for NG-SWG Pro) | No self-serve free tier; 14–30 day sales-led Proof of Value (PoV) | ~$11B–$12B valuation; ~$850M–$862M LTM revenue |
| **[Cato Networks (Cato SSE 360)](https://catonetworks.com)** | Single-pass cloud SASE platform integrating Secure Web Gateway, inline TLS inspection, IPS, CASB, and DLP across a global private backbone. | Custom quote-based per user + bandwidth/socket (annual contract) | No self-serve free tier; guided Proof of Concept (PoC) via sales/partners | ~$4.8B valuation; ~$415M+ ARR |
| **[Forcepoint ONE (Secure Web Gateway)](https://forcepoint.com)** | Data-first SSE and SWG platform combining web content filtering, Zero-Trust CDR (Content Disarm and Reconstruction), RBI, and unified DLP policies. | Starts at $55/user/year (Web Security Edition, 500-user minimum) | No self-serve free tier; 14–30 day sales-led evaluation/pilot | ~$1.9B historical acquisition benchmark; ~$200M–$600M+ ARR |
| **[Lookout Cloud Security Platform (SSE)](https://lookout.com)** | Unified Security Service Edge combining Secure Web Gateway, CASB, and Zero Trust Network Access (ZTNA) with mobile-to-cloud endpoint intelligence. | Custom quote-based per user (SSE/CASB/SWG bundle) | No self-serve free tier; free trial/demo on request via sales | ~$1B–$1.4B valuation; ~$260M–$270M annual revenue |
| **[Menlo Security](https://menlosecurity.com)** | Cloud Secure Web Gateway powered by Isolation Core™ technology that executes all web content in disposable remote browser containers to eliminate zero-day web threats. | Custom enterprise quote (File Protection add-on starts at $500/month) | No self-serve free tier; 14-day trial for File Protection via AWS, PoC for core platform | ~$800M valuation; ~$100M+ ARR |
| **[iboss Cloud Platform](https://iboss.com)** | Containerized cloud Secure Web Gateway architecture providing direct-to-cloud web security, malware defense, and data loss prevention for distributed workforces. | Starts ~£11–£16/user/year (Zero Trust Core, ~$5,000+ annual minimum) | 7-day evaluation trial / sales-led Proof of Concept (PoC) | ~$580M valuation; private (tens of millions+ ARR) |

## 🔓 Open-Source GitHub Projects

- **[Pi-hole (`pi-hole/pi-hole`)](https://github.com/pi-hole/pi-hole)** [![GitHub_Stars](https://img.shields.io/github/stars/pi-hole/pi-hole?style=social&color=white)](https://github.com/pi-hole/pi-hole/stargazers)  
  Ubiquitous open-source network-level DNS sinkhole blocking malicious domains, telemetry, and unwanted content across all client devices on a network.

- **[mitmproxy (`mitmproxy/mitmproxy`)](https://github.com/mitmproxy/mitmproxy)** [![GitHub_Stars](https://img.shields.io/github/stars/mitmproxy/mitmproxy?style=social&color=white)](https://github.com/mitmproxy/mitmproxy/stargazers)  
  Interactive, TLS-capable intercepting HTTP/HTTPS/HTTP3 proxy written in Python with programmable addon scripts for custom traffic inspection, header rewriting, and DLP filtering.

- **[AdGuard Home (`AdguardTeam/AdGuardHome`)](https://github.com/AdguardTeam/AdGuardHome)** [![GitHub_Stars](https://img.shields.io/github/stars/AdguardTeam/AdGuardHome?style=social&color=white)](https://github.com/AdguardTeam/AdGuardHome/stargazers)  
  Network-wide open-source DNS proxy and content blocker supporting DNS-over-HTTPS (DoH), DNS-over-TLS (DoT), DNS-over-QUIC (DoQ), Safe Browsing, and per-client filtering rules.

- **[Envoy Proxy (`envoyproxy/envoy`)](https://github.com/envoyproxy/envoy)** [![GitHub_Stars](https://img.shields.io/github/stars/envoyproxy/envoy?style=social&color=white)](https://github.com/envoyproxy/envoy/stargazers)  
  CNCF graduated cloud-native edge and service proxy widely deployed as a programmable forward/egress gateway with dynamic RBAC, TLS inspection, and external authorization hooks.

- **[Neko (`m1k1o/neko`)](https://github.com/m1k1o/neko)** [![GitHub_Stars](https://img.shields.io/github/stars/m1k1o/neko?style=social&color=white)](https://github.com/m1k1o/neko/stargazers)  
  Self-hosted virtual browser running inside an isolated Docker container streamed via WebRTC—ideal for isolating untrusted links and risky web browsing sessions.

- **[CrowdSec (`crowdsecurity/crowdsec`)](https://github.com/crowdsecurity/crowdsec)** [![GitHub_Stars](https://img.shields.io/github/stars/crowdsecurity/crowdsec?style=social&color=white)](https://github.com/crowdsecurity/crowdsec/stargazers)  
  Collaborative open-source intrusion prevention engine sharing real-time malicious IP reputation feeds that plug directly into OPNsense, pfSense, Envoy, and DNS/proxy blocklists.

- **[CoreDNS (`coredns/coredns`)](https://github.com/coredns/coredns)** [![GitHub_Stars](https://img.shields.io/github/stars/coredns/coredns?style=social&color=white)](https://github.com/coredns/coredns/stargazers)  
  CNCF graduated plugin-driven DNS server adaptable for cloud-native Kubernetes egress DNS filtering, policy enforcement, and threat-feed sinkholing.

- **[dnscrypt-proxy (`DNSCrypt/dnscrypt-proxy`)](https://github.com/DNSCrypt/dnscrypt-proxy)** [![GitHub_Stars](https://img.shields.io/github/stars/DNSCrypt/dnscrypt-proxy?style=social&color=white)](https://github.com/DNSCrypt/dnscrypt-proxy/stargazers)  
  Flexible DNS proxy supporting encrypted DNS protocols (DNSCrypt, DoH, Anonymized DNS), local blocklists, cloaking, and query logging.

- **[Technitium DNS Server (`TechnitiumSoftware/DnsServer`)](https://github.com/TechnitiumSoftware/DnsServer)** [![GitHub_Stars](https://img.shields.io/github/stars/TechnitiumSoftware/DnsServer?style=social&color=white)](https://github.com/TechnitiumSoftware/DnsServer/stargazers)  
  Full-featured open-source authoritative and recursive DNS server with built-in blocklist zones, DoH/DoT encryption, conditional forwarding, and enterprise web administration.

- **[ClamAV (`Cisco-Talos/clamav`)](https://github.com/Cisco-Talos/clamav)** [![GitHub_Stars](https://img.shields.io/github/stars/Cisco-Talos/clamav?style=social&color=white)](https://github.com/Cisco-Talos/clamav/stargazers)  
  Cisco Talos-maintained open-source antivirus engine widely integrated into open-source SWGs via ICAP/Milter to scan web downloads, archives, and documents in transit.

- **[Blocky (`0xERR0R/blocky`)](https://github.com/0xERR0R/blocky)** [![GitHub_Stars](https://img.shields.io/github/stars/0xERR0R/blocky?style=social&color=white)](https://github.com/0xERR0R/blocky/stargazers)  
  Fast, lightweight open-source DNS proxy and ad/malware blocker written in Go supporting Prometheus metrics, DoH/DoT, multi-group client policies, and Redis caching.

- **[HAProxy (`haproxy/haproxy`)](https://github.com/haproxy/haproxy)** [![GitHub_Stars](https://img.shields.io/github/stars/haproxy/haproxy?style=social&color=white)](https://github.com/haproxy/haproxy/stargazers)  
  High-performance open-source TCP/HTTP proxy capable of SNI-based domain routing, TLS termination, and egress ACLs.

- **[Suricata (`OISF/suricata`)](https://github.com/OISF/suricata)** [![GitHub_Stars](https://img.shields.io/github/stars/OISF/suricata?style=social&color=white)](https://github.com/OISF/suricata/stargazers)  
  High-performance open-source inline Intrusion Prevention System (IPS) and Network Security Monitoring engine inspecting web payloads and TLS SNI/JA4 fingerprints.

- **[Tinyproxy (`tinyproxy/tinyproxy`)](https://github.com/tinyproxy/tinyproxy)** [![GitHub_Stars](https://img.shields.io/github/stars/tinyproxy/tinyproxy?style=social&color=white)](https://github.com/tinyproxy/tinyproxy/stargazers)  
  Lightweight, high-speed HTTP/HTTPS proxy daemon written in C ideal for embedded appliances, branch gateways, and containerized egress filtering.

- **[pfSense Community Edition (`pfsense/pfsense`)](https://github.com/pfsense/pfsense)** [![GitHub_Stars](https://img.shields.io/github/stars/pfsense/pfsense?style=social&color=white)](https://github.com/pfsense/pfsense/stargazers)  
  Widely deployed open-source firewall/router distribution supporting Squid + SquidGuard URL filtering, pfBlockerNG DNS/IP sinkholing, and ClamAV ICAP antivirus scanning.

- **[3proxy (`3proxy/3proxy`)](https://github.com/3proxy/3proxy)** [![GitHub_Stars](https://img.shields.io/github/stars/3proxy/3proxy?style=social&color=white)](https://github.com/3proxy/3proxy/stargazers)  
  Tiny, cross-platform open-source proxy server supporting HTTP, HTTPS, SOCKS4/5, and access control lists for lightweight egress gateways.

- **[Unbound (`NLnetLabs/unbound`)](https://github.com/NLnetLabs/unbound)** [![GitHub_Stars](https://img.shields.io/github/stars/NLnetLabs/unbound?style=social&color=white)](https://github.com/NLnetLabs/unbound/stargazers)  
  Validating, recursive, caching DNS resolver supporting DNSSEC, RPZ (Response Policy Zones) threat feeds, and DoT/DoH.

- **[OPNsense (`opnsense/core`)](https://github.com/opnsense/core)** [![GitHub_Stars](https://img.shields.io/github/stars/opnsense/core?style=social&color=white)](https://github.com/opnsense/core/stargazers)  
  Enterprise-grade open-source firewall and routing platform bundling Squid forward proxy, SSL inspection, Unbound DNS blocklists, Suricata IPS, and Zenarmor NGFW plugins.

- **[Squid Cache (`squid-cache/squid`)](https://github.com/squid-cache/squid)** [![GitHub_Stars](https://img.shields.io/github/stars/squid-cache/squid?style=social&color=white)](https://github.com/squid-cache/squid/stargazers)  
  Industry-standard open-source caching and forwarding HTTP/HTTPS web proxy supporting SSL-Bump TLS inspection, ACL URL/domain filtering, LDAP/Kerberos auth, and ICAP integration.

- **[Smokescreen (`stripe/smokescreen`)](https://github.com/stripe/smokescreen)** [![GitHub_Stars](https://img.shields.io/github/stars/stripe/smokescreen?style=social&color=white)](https://github.com/stripe/smokescreen/stargazers)  
  Stripe's open-source, security-focused HTTP/HTTPS egress proxy preventing Server-Side Request Forgery (SSRF) and enforcing strict outbound domain/IP allowlists for workloads.

- **[KasmVNC / Kasm Workspaces Open-Source Images (`kasmtech/workspaces-images`)](https://github.com/kasmtech/workspaces-images)** [![GitHub_Stars](https://img.shields.io/github/stars/kasmtech/workspaces-images?style=social&color=white)](https://github.com/kasmtech/workspaces-images/stargazers)  
  Containerized Remote Browser Isolation (RBI) ecosystem streaming disposable, sandboxed Chrome/Firefox/Tor browsers over WebRTC (Menlo Security open-source equivalent).

- **[e2guardian (`e2guardian/e2guardian`)](https://github.com/e2guardian/e2guardian)** [![GitHub_Stars](https://img.shields.io/github/stars/e2guardian/e2guardian?style=social&color=white)](https://github.com/e2guardian/e2guardian/stargazers)  
  Dedicated open-source web content filter (DansGuardian successor) that sits alongside Squid to filter web pages via phrase weighting, MIME/file-extension blocking, and SSL MITM.

- **[SquidClamav (`darold/squidclamav`)](https://github.com/darold/squidclamav)** [![GitHub_Stars](https://img.shields.io/github/stars/darold/squidclamav?style=social&color=white)](https://github.com/darold/squidclamav/stargazers)  
  Open-source ICAP antivirus bridge connecting Squid forward proxies directly to ClamAV for real-time inline malware scanning of HTTP/HTTPS file downloads.

- **[c-icap (`c-icap/c-icap-server`)](https://github.com/c-icap/c-icap-server)** [![GitHub_Stars](https://img.shields.io/github/stars/c-icap/c-icap-server?style=social&color=white)](https://github.com/c-icap/c-icap-server/stargazers)  
  Open-source ICAP server implementation enabling content adaptation and antivirus scanning integration with Squid and other ICAP-capable proxies.

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Secure-Web-Gateway-SWG&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Secure-Web-Gateway-SWG&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome-Secure-Web-Gateway-SWG**! 🙏

If you find this curated list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new SWG tools or updates
- 📢 **Sharing** it with your network and security engineering peers

<a href="https://github.com/sponsors/ishandutta2007"><img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-Sponsor-ea4aaa?style=for-the-badge&logo=github-sponsors&logoColor=white" alt="Sponsor on GitHub" /></a>
