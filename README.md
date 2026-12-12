# Awesome-Secure-Web-Gateway-SWG

# Top Secure Web Gateway (SWG) Ecosystem

**Curated List of SaaS/Enterprise Platforms & Open-Source GitHub Projects**  
*Focused on Forward Web Proxies, SSL/TLS Inspection, URL & Content Filtering, DNS Sinkholing, Malware/ICAP Scanning, Browser Isolation & Zero-Trust SSE*  
**Last updated: December 2026**

This repository tracks notable **SaaS/enterprise platforms** and **open-source projects** for **Secure Web Gateways (SWGs)**. These systems sit between users and the open internet to enforce acceptable-use URL filtering, inspect encrypted HTTPS/TLS traffic, block malware and phishing domains via DNS/proxy policies, enforce Data Loss Prevention (DLP), and provide Remote Browser Isolation (RBI).

**Examples** include Cloudflare Gateway (Cloudflare One), Zscaler Internet Access (ZIA), Cisco Umbrella, Netskope Secure Web Gateway, Palo Alto Prisma Access, Forcepoint SWG, iboss, Menlo Security, Lookout SSE, and Cato Networks (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for enterprise forward HTTP/HTTPS proxies, ICAP content-adaptation & antivirus scanning engines, DNS-level threat filtering servers, Web Application & Egress Firewalls, and containerized Remote Browser Isolation (RBI) tools — ideal for network security architects, sysadmins, DevSecOps engineers, and enterprise IT teams.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Cloudflare Gateway (Cloudflare One)](https://cloudflare.com)**  
  Cloud-native Secure Web Gateway and DNS filtering service inspecting HTTP/S traffic, blocking malware/phishing, enforcing DLP, and isolating risky websites across Cloudflare's Anycast edge.

- **[Zscaler Internet Access (ZIA)](https://zscaler.com)**  
  Cloud-delivered Security Service Edge (SSE) and SWG platform providing inline TLS/SSL inspection, cyberthreat protection, cloud sandbox, CASB, and DLP at global scale.

- **[Cisco Umbrella](https://cisco.com)**  
  Cloud security platform converging DNS-layer security, full Secure Web Gateway proxy, cloud-delivered firewall, and CASB powered by Cisco Talos threat intelligence.

- **[Netskope Intelligent SSE (Secure Web Gateway)](https://netskope.com)**  
  Cloud-native SWG and CASB platform offering deep visibility and granular inline policy control over web traffic, SaaS applications, and generative AI tools.

- **[Palo Alto Networks Prisma Access](https://paloaltonetworks.com)**  
  Cloud-delivered SASE and Secure Web Gateway uniting URL filtering, inline ML-powered threat prevention, DNS security, and Autonomous Digital Experience Management.

- **[Forcepoint ONE (Secure Web Gateway)](https://forcepoint.com)**  
  Data-first SSE and SWG platform combining web content filtering, Zero-Trust CDR (Content Disarm and Reconstruction), RBI, and unified DLP policies.

- **[iboss Cloud Platform](https://iboss.com)**  
  Containerized cloud Secure Web Gateway architecture providing direct-to-cloud web security, malware defense, and data loss prevention for distributed workforces.

- **[Menlo Security](https://menlosecurity.com)**  
  Cloud Secure Web Gateway powered by Isolation Core™ technology that executes all web content in disposable remote browser containers to eliminate zero-day web threats.

- **[Lookout Cloud Security Platform (SSE)](https://lookout.com)**  
  Unified Security Service Edge combining Secure Web Gateway, CASB, and Zero Trust Network Access (ZTNA) with mobile-to-cloud endpoint intelligence.

- **[Cato Networks (Cato SSE 360)](https://catonetworks.com)**  
  Single-pass cloud SASE platform integrating Secure Web Gateway, inline TLS inspection, IPS, CASB, and DLP across a global private backbone.

## Open-Source GitHub Projects

- **[Squid Cache (`squid-cache/squid`)](https://github.com)**  
  Industry-standard open-source caching and forwarding HTTP/HTTPS web proxy supporting SSL-Bump TLS inspection, ACL URL/domain filtering, LDAP/Kerberos auth, and ICAP integration.

- **[mitmproxy (`mitmproxy/mitmproxy`)](https://github.com)**  
  Interactive, TLS-capable intercepting HTTP/HTTPS/HTTP3 proxy written in Python with programmable addon scripts for custom traffic inspection, header rewriting, and DLP filtering.

- **[Privoxy (`privoxy/privoxy`)](https://github.com)**  
  Established non-caching open-source web proxy with advanced filtering capabilities for enhancing privacy, modifying web page data/headers, and blocking ads and trackers.

- **[Tinyproxy (`tinyproxy/tinyproxy`)](https://github.com)**  
  Lightweight, high-speed HTTP/HTTPS proxy daemon written in C ideal for embedded appliances, branch gateways, and containerized egress filtering.

- **[Envoy Proxy (`envoyproxy/envoy`)](https://github.com)**  
  CNCF graduated cloud-native edge and service proxy widely deployed as a programmable forward/egress gateway with dynamic RBAC, TLS inspection, and external authorization hooks.

- **[OPNsense (`opnsense/core`)](https://github.com)**  
  Enterprise-grade open-source firewall and routing platform bundling Squid forward proxy, SSL inspection, Unbound DNS blocklists, Suricata IPS, and Zenarmor NGFW plugins.

- **[pfSense Community Edition (`pfsense/pfsense`)](https://github.com)**  
  Widely deployed open-source firewall/router distribution supporting Squid + SquidGuard URL filtering, pfBlockerNG DNS/IP sinkholing, and ClamAV ICAP antivirus scanning.

- **[e2guardian (`e2guardian/e2guardian`)](https://github.com)**  
  Dedicated open-source web content filter (DansGuardian successor) that sits alongside Squid to filter web pages via phrase weighting, MIME/file-extension blocking, and SSL MITM.

- **[c-icap (`c-icap/c-icap-server`) & SquidClamav (`darold/squidclamav`)](https://github.com)**  
  Open-source ICAP server and antivirus bridge connecting Squid forward proxies directly to ClamAV for real-time inline malware scanning of HTTP/HTTPS file downloads.

- **[ClamAV (`Cisco-Talos/clamav`)](https://github.com)**  
  Cisco Talos-maintained open-source antivirus engine widely integrated into open-source SWGs via ICAP/Milter to scan web downloads, archives, and documents in transit.

- **[Pi-hole (`pi-hole/pi-hole`)](https://github.com)**  
  Ubiquitous open-source network-level DNS sinkhole blocking malicious domains, telemetry, and unwanted content across all client devices on a network.

- **[AdGuard Home (`AdguardTeam/AdGuardHome`)](https://github.com)**  
  Network-wide open-source DNS proxy and content blocker supporting DNS-over-HTTPS (DoH), DNS-over-TLS (DoT), DNS-over-QUIC (DoQ), Safe Browsing, and per-client filtering rules.

- **[Technitium DNS Server (`TechnitiumSoftware/DnsServer`)](https://github.com)**  
  Full-featured open-source authoritative and recursive DNS server with built-in blocklist zones, DoH/DoT encryption, conditional forwarding, and enterprise web administration.

- **[CoreDNS (`coredns/coredns`)](https://github.com)**  
  CNCF graduated plugin-driven DNS server adaptable for cloud-native Kubernetes egress DNS filtering, policy enforcement, and threat-feed sinkholing.

- **[Blocky (`0xERR0R/blocky`)](https://github.com)**  
  Fast, lightweight open-source DNS proxy and ad/malware blocker written in Go supporting Prometheus metrics, DoH/DoT, multi-group client policies, and Redis caching.

- **[KasmVNC / Kasm Workspaces Open-Source Images (`kasmtech/workspaces-images`)](https://github.com)**  
  Containerized Remote Browser Isolation (RBI) ecosystem streaming disposable, sandboxed Chrome/Firefox/Tor browsers over WebRTC (Menlo Security open-source equivalent).

- **[Neko (`m1k1o/neko`)](https://github.com)**  
  Self-hosted virtual browser running inside an isolated Docker container streamed via WebRTC—ideal for isolating untrusted links and risky web browsing sessions.

- **[Suricata (`OISF/suricata`)](https://github.com)**  
  High-performance open-source inline Intrusion Prevention System (IPS) and Network Security Monitoring engine inspecting web payloads and TLS SNI/JA4 fingerprints.

- **[CrowdSec (`crowdsecurity/crowdsec`)](https://github.com)**  
  Collaborative open-source intrusion prevention engine sharing real-time malicious IP reputation feeds that plug directly into OPNsense, pfSense, Envoy, and DNS/proxy blocklists.

- **[Smokescreen (`stripe/smokescreen`)](https://github.com)**  
  Stripe's open-source, security-focused HTTP/HTTPS egress proxy preventing Server-Side Request Forgery (SSRF) and enforcing strict outbound domain/IP allowlists for workloads.

### Additional Strong Open-Source Options

- **[SafeSquid / Diladele Web Safety / Artica Proxy Community](https://github.com)** for open-source web filtering and proxy management ecosystems built around Squid and ICAP.
- **[Unbound (`NLnetLabs/unbound`)](https://github.com)** for a validating, recursive, caching DNS resolver supporting DNSSEC, RPZ (Response Policy Zones) threat feeds, and DoT/DoH.
- **[HAProxy (`haproxy/haproxy`)](https://github.com)** for a high-performance open-source TCP/HTTP proxy capable of SNI-based domain routing, TLS termination, and egress ACLs.
