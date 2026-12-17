# Networking Fundamentals for DevOps & Cloud Engineers (4+ Years)

> An end-to-end, practical networking curriculum and interview reference for DevOps, SRE, Cloud, Platform and Infrastructure Engineers.

**Goal:** Understand how requests travel from a client to an application, how cloud and container networks are built, and how to diagnose failures using evidence. This is a study guide and practical checklist—not a substitute for production experience.

## How to use this guide

1. Follow the topics in order; later topics depend on earlier ones.
2. Draw each traffic flow before memorising terminology.
3. Run the Linux commands in a lab and explain what each result proves.
4. Complete the incident scenarios without jumping straight to a fix.
5. Document symptoms, evidence, root cause, remediation, verification and prevention.

## Table of contents

1. [Networking mental model](#1-networking-mental-model)
2. [Core concepts and terminology](#2-core-concepts-and-terminology)
3. [OSI and TCP-IP models](#3-osi-and-tcp-ip-models)
4. [Ethernet, MAC, ARP, switching and VLANs](#4-ethernet-mac-arp-switching-and-vlans)
5. [IP addressing, CIDR and subnetting](#5-ip-addressing-cidr-and-subnetting)
6. [Routing and packet forwarding](#6-routing-and-packet-forwarding)
7. [TCP, UDP, ports and sockets](#7-tcp-udp-ports-and-sockets)
8. [DNS end to end](#8-dns-end-to-end)
9. [DHCP and NAT](#9-dhcp-and-nat)
10. [HTTP, HTTPS and TLS](#10-http-https-and-tls)
11. [Proxies and load balancing](#11-proxies-and-load-balancing)
12. [Firewalls and network security](#12-firewalls-and-network-security)
13. [Linux networking for operations](#13-linux-networking-for-operations)
14. [Troubleshooting methodology](#14-troubleshooting-methodology)
15. [AWS networking](#15-aws-networking)
16. [Azure and Google Cloud networking](#16-azure-and-google-cloud-networking)
17. [Docker networking](#17-docker-networking)
18. [Kubernetes networking](#18-kubernetes-networking)
19. [Observability and packet analysis](#19-observability-and-packet-analysis)
20. [Production design and reliability](#20-production-design-and-reliability)
21. [Hands-on labs](#21-hands-on-labs)
22. [4+ year interview scenarios](#22-4-year-interview-scenarios)
23. [Readiness checklist](#23-readiness-checklist)
24. [Reference links](#24-reference-links)

---

## 1. Networking mental model

A network lets systems exchange data using agreed addressing and communication protocols.

When a user opens `https://app.example.com`, a simplified flow is:

1. The browser checks its own cache and local name-resolution sources.
2. DNS resolution obtains an address for the hostname.
3. The client selects a route and sends packets towards the destination.
4. A transport connection is established (commonly TCP; HTTP/3 uses QUIC over UDP).
5. TLS authenticates the server and establishes encryption for HTTPS.
6. HTTP carries the request and response.
7. Firewalls, proxies, load balancers, gateways or service meshes may inspect and forward traffic.
8. The application processes the request and returns a response.

**Keep these questions separate:**
- DNS: Which address belongs to this name?
- Routing: Which next hop should receive this packet?
- Transport: Can this process communicate through this port/protocol?
- TLS: Is the peer authenticated and is the connection encrypted?
- HTTP: What request is being made and what response was returned?

Draw and explain these flows:
- Laptop → Internet → public load balancer → private application → database.
- Private subnet workload → NAT gateway → Internet.
- Pod → Kubernetes Service → destination Pod.
- Client → recursive DNS resolver → authoritative DNS.
- Application → private database endpoint.

Read: [Cloudflare Learning Center](https://www.cloudflare.com/learning/) · [AWS Networking Essentials](https://aws.amazon.com/getting-started/aws-networking-essentials/)

## 2. Core concepts and terminology

| Term | Meaning |
|---|---|
| Host | Device or endpoint communicating on a network |
| Interface | Physical or virtual network connection |
| Packet | Network-layer unit, commonly an IP packet |
| Frame | Link-layer unit carried over a local link |
| Segment | Common term for a TCP transport unit |
| Datagram | Common term for a UDP or IP unit |
| Bandwidth | Maximum data-carrying capacity |
| Throughput | Actual achieved data rate |
| Latency | Time taken for data to travel |
| Jitter | Variation in packet delay |
| Packet loss | Packets that fail to reach their destination |
| MTU | Maximum transmission unit supported by a link at a given layer |
| Port | Transport-layer endpoint identifier |
| Socket | Communication endpoint, commonly represented by protocol, IP and port |

Know LAN, WAN, WLAN, VPN, VLAN, subnet, point-to-point, hub-and-spoke and mesh topologies.

### Traffic delivery types

- **Unicast:** one sender to one destination.
- **Broadcast:** one sender to all nodes in an IPv4 broadcast domain.
- **Multicast:** one sender to a subscribed group.
- **Anycast:** the same address is announced from multiple locations; routing selects one instance.

### Common ports to recognise

| Port | Protocol/service | Typical purpose |
|---:|---|---|
| 20/21 | FTP | Legacy file transfer |
| 22 | SSH | Secure remote administration |
| 25 | SMTP | Mail transfer |
| 53 | DNS | Name resolution over UDP and TCP |
| 67/68 | DHCP | IPv4 configuration |
| 80 | HTTP | Unencrypted web |
| 110 | POP3 | Mail retrieval |
| 123 | NTP | Time synchronisation |
| 143 | IMAP | Mail access |
| 161/162 | SNMP | Monitoring and traps |
| 389/636 | LDAP/LDAPS | Directory access |
| 443 | HTTPS | HTTP over TLS |
| 445 | SMB | Windows file sharing |
| 465/587 | SMTP over TLS/submission | Secure mail submission |
| 514 | Syslog | Traditional syslog transport |
| 3306 | MySQL | Database |
| 5432 | PostgreSQL | Database |
| 6379 | Redis | Cache/database |
| 8080/8443 | Common alternate web ports | Application-specific |
| 9090 | Prometheus default UI/API | Monitoring |
| 10250 | Kubernetes kubelet HTTPS | Node agent API; restrict carefully |

Do not assume a service always uses its default port. Verify the actual listener and configuration.

Reference: [IANA Port Registry](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml)

## 3. OSI and TCP-IP models

### OSI seven-layer model

| Layer | Name | Examples | Troubleshooting question |
|---:|---|---|---|
| 7 | Application | HTTP, DNS, SMTP | Is the application/protocol behaving correctly? |
| 6 | Presentation | Encoding, encryption concepts | Can endpoints interpret/protect the data? |
| 5 | Session | Session management concepts | Is the communication session maintained? |
| 4 | Transport | TCP, UDP | Is the port and transport working? |
| 3 | Network | IPv4/IPv6, ICMP, routing | Is the destination address reachable? |
| 2 | Data link | Ethernet, MAC, ARP, VLAN | Can the frame reach the next hop locally? |
| 1 | Physical | Cable, radio, optics | Is the physical link available? |

OSI is a conceptual troubleshooting model; real protocol stacks do not always map neatly to one layer.

### TCP/IP model

A common four-layer model is Application, Transport, Internet and Link/Network Access.

### Encapsulation

As data moves down the stack, it is wrapped with transport, IP and link-layer headers. The receiver decapsulates it in reverse order.

Know the distinction between application data, TCP segment/UDP datagram, IP packet and Ethernet frame.

Reference: [Cloudflare – OSI model](https://www.cloudflare.com/learning/ddos/glossary/open-systems-interconnection-model-osi/)

## 4. Ethernet, MAC, ARP, switching and VLANs

### MAC and switching

- A MAC address identifies a network interface at the link layer on a local network.
- Ethernet switches learn source MAC addresses and build a forwarding (CAM) table.
- A switch forwards known unicast frames to the appropriate port.
- A router separates IP networks and forwards packets between them.

### ARP (IPv4)

ARP maps an IPv4 address to a link-layer address on the local network.

1. The host checks its ARP/neighbor cache.
2. If no entry exists, it broadcasts an ARP request on the local Layer-2 network.
3. The target responds with its MAC address.
4. The sender caches the mapping for a period.

If the destination is outside the local subnet, the host normally resolves the MAC address of its **default gateway**, not the remote destination.

IPv6 uses Neighbor Discovery Protocol (NDP), based on ICMPv6, instead of ARP.

### VLANs

A VLAN logically separates Layer-2 broadcast domains. Understand access ports, trunk ports, 802.1Q tags and why routing is needed between VLANs unless a Layer-2 design bridges them.

```bash
ip link
ip neigh
bridge link
```

Reference: [Cloudflare – ARP](https://www.cloudflare.com/learning/network-layer/what-is-arp/)

## 5. IP addressing, CIDR and subnetting

### IPv4

IPv4 uses 32-bit addresses, commonly written in dotted-decimal notation, e.g. `192.168.1.10`.

Understand:
- Network address and host address.
- Subnet mask and CIDR prefix.
- Network and broadcast addresses.
- Usable host range and special subnet sizes.
- Private, public, loopback, link-local and reserved ranges.
- Default gateway.
- Overlapping CIDR ranges and why they complicate peering/VPN connectivity.

### Important IPv4 ranges

| Range | Purpose |
|---|---|
| `10.0.0.0/8` | Private |
| `172.16.0.0/12` | Private |
| `192.168.0.0/16` | Private |
| `127.0.0.0/8` | Loopback |
| `169.254.0.0/16` | Link-local |
| `0.0.0.0/0` | Default route / all IPv4 destinations |
| `255.255.255.255` | Limited broadcast |

### CIDR reference

A `/24` has 24 network bits and 8 host bits: 256 total IPv4 addresses. Conventional usable-host counts below exclude network and broadcast addresses; cloud providers may reserve additional addresses.

| CIDR | Total addresses | Conventional usable hosts |
|---|---:|---:|
| `/16` | 65,536 | 65,534 |
| `/20` | 4,096 | 4,094 |
| `/24` | 256 | 254 |
| `/25` | 128 | 126 |
| `/26` | 64 | 62 |
| `/27` | 32 | 30 |
| `/28` | 16 | 14 |
| `/30` | 4 | 2 |
| `/31` | 2 | Point-to-point use (RFC 3021) |
| `/32` | 1 | Single host route |

Cloud platforms have provider-specific reservations. AWS, for example, reserves five IPv4 addresses in each subnet, so do not blindly apply conventional usable-host arithmetic to cloud subnet capacity.

Be able to:
- Calculate network, broadcast and host range from an IP/CIDR.
- Determine whether two IPs are in the same subnet.
- Split a VPC CIDR into non-overlapping subnets across AZs.
- Identify overlapping address spaces.
- Explain why larger prefixes contain fewer addresses.

### IPv6

Understand 128-bit address notation and compression, global unicast, link-local (`fe80::/10`), unique local (`fc00::/7`), loopback (`::1`), `/64` prefixes, SLAAC, DHCPv6 and NDP. IPv6 does not use broadcast.

```bash
ip -br address
ip route
ip -6 route
```

References: [RFC 1918 – Private IPv4](https://www.rfc-editor.org/rfc/rfc1918) · [RFC 4632 – CIDR](https://www.rfc-editor.org/rfc/rfc4632) · [DigitalOcean CIDR guide](https://www.digitalocean.com/community/tutorials/understanding-ip-addresses-subnets-and-cidr-notation-for-networking)

## 6. Routing and packet forwarding

A host checks its routing table to determine the next hop and outgoing interface. Routers perform similar lookups to forward packets between networks.

Understand:
- Connected, static and dynamic routes.
- Default routes (`0.0.0.0/0`, `::/0`).
- Next hop and egress interface.
- Longest-prefix match: the most specific matching route is generally selected.
- Route metrics and policy routing.
- Asymmetric routing and stateful firewall implications.

### Routing protocols

- **BGP:** path-vector protocol, widely used between networks and in cloud/hybrid connectivity.
- **OSPF:** link-state interior gateway protocol.
- **IS-IS:** link-state interior gateway protocol.
- **Static routing:** manually configured routes.

A DevOps engineer should understand their purpose and read a route path; deep protocol engineering is role-dependent.

```bash
ip route
ip route get 8.8.8.8
ip rule
traceroute 8.8.8.8
tracepath 8.8.8.8
```

Reference: [Cloudflare – Routing](https://www.cloudflare.com/learning/network-layer/what-is-routing/)

## 7. TCP, UDP, ports and sockets

### TCP

TCP provides a reliable, ordered byte stream. Know:
- Three-way handshake: SYN → SYN-ACK → ACK.
- Sequence and acknowledgement numbers.
- Retransmission and timeout.
- Flow control (receive window).
- Congestion control.
- FIN/ACK teardown and RST.
- Half-open connections and connection states.
- Keepalive vs application health checks.
- TIME_WAIT and why it exists.
- Socket exhaustion and ephemeral ports.

A successful TCP handshake proves a transport connection was established; it does **not** prove the application is healthy.

### UDP

UDP is connectionless and has no built-in delivery, ordering or retransmission guarantee. Applications may implement reliability themselves. DNS commonly uses UDP but can use TCP. QUIC uses UDP.

### TCP vs UDP

| TCP | UDP |
|---|---|
| Connection-oriented | Connectionless |
| Reliable, ordered byte stream | Best-effort datagrams |
| Retransmission and flow control | No built-in retransmission or flow control |
| More protocol state | Less protocol state |
| HTTP/1.1 and HTTP/2 commonly use TCP | DNS often uses UDP; QUIC uses UDP |

Know QUIC at a high level: it runs over UDP and underpins HTTP/3, providing encrypted transport and stream multiplexing.

### Ports and sockets

Understand listening vs established sockets, source/destination ports, ephemeral client ports and the five-tuple: source IP, source port, destination IP, destination port and protocol.

```bash
ss -lntup
ss -ant
ss -s
nc -vz example.com 443
```

References: [RFC 9293 – TCP](https://www.rfc-editor.org/rfc/rfc9293) · [RFC 768 – UDP](https://www.rfc-editor.org/rfc/rfc768)

## 8. DNS end to end

DNS is a distributed hierarchical naming system that returns records for domain names.

### Full recursive lookup

For a cold-cache lookup of `api.example.com`:

1. Browser/application checks its DNS cache.
2. The operating system checks local name-resolution sources, including cache and hosts file.
3. A stub resolver sends a query to a configured recursive resolver.
4. If the recursive resolver has no cached answer, it queries a root nameserver.
5. The root refers it to the relevant TLD nameservers (e.g. `.com`).
6. The TLD server refers it to the domain's authoritative nameservers.
7. The authoritative server returns the requested record or a response such as NXDOMAIN.
8. The recursive resolver caches the result according to TTL and returns it to the client.

**Important:** The root, TLD and authoritative steps are normally performed by the recursive resolver, not the browser. Caching and delegation information can skip some steps.

### DNS components

- **Stub resolver:** client-side component sending queries to a recursive resolver.
- **Recursive resolver:** obtains an answer on behalf of the client.
- **Root nameserver:** directs queries towards TLD nameservers.
- **TLD nameserver:** directs queries to authoritative servers for a domain.
- **Authoritative nameserver:** serves records for a DNS zone.
- **Zone:** administrative portion of the DNS namespace.
- **Registrar:** company through which a domain registration is obtained; distinct from DNS hosting.
- **Delegation:** referral to authoritative nameservers for a zone/subdomain.

### DNS record types

| Record | Purpose |
|---|---|
| A | Name to IPv4 address |
| AAAA | Name to IPv6 address |
| CNAME | Alias from one DNS name to another |
| MX | Mail exchanger for a domain |
| TXT | Text data; often SPF, verification or policy |
| NS | Nameservers authoritative for a zone |
| SOA | Zone authority and serial/timer information |
| PTR | Reverse lookup from address to name |
| SRV | Service location: target, port, priority and weight |
| CAA | Which certificate authorities may issue certificates for a domain |

A CNAME generally cannot coexist with other data at the same owner name. DNS providers may offer ALIAS/ANAME or flattened records as provider-specific features.

### Recursive vs iterative

- Recursive query: client asks resolver for a final answer or error.
- Iterative query: server may return the best referral it has; the querying resolver follows it.

### TTL and caching

TTL is the time a DNS record may be cached. A lower TTL makes a change eligible to be observed sooner but does not guarantee immediate global change. Caches may retain data until expiry; negative answers can also be cached.

### DNS response outcomes

- `NOERROR`: no DNS error; inspect whether the requested record exists in the answer.
- `NXDOMAIN`: queried name does not exist.
- `SERVFAIL`: server could not complete processing.
- `REFUSED`: server refused the query.
- `NODATA`: common description for a successful response with no requested record type; not a distinct DNS response code.

### Transport and security

- DNS traditionally uses UDP port 53; TCP port 53 is also required for cases such as large responses and zone transfers.
- DoT: DNS over TLS.
- DoH: DNS over HTTPS.
- DNSSEC: authenticates DNS data origin and integrity; it does **not** encrypt DNS queries.
- AXFR/IXFR: zone transfer mechanisms; restrict to authorised servers.

### Forward and reverse lookup

- Forward: name → address (`A`/`AAAA`).
- Reverse: address → name (`PTR`).

### DNS commands

```bash
cat /etc/resolv.conf
getent hosts api.example.com
nslookup api.example.com
dig api.example.com
dig api.example.com A
dig api.example.com AAAA
dig api.example.com CNAME
dig @1.1.1.1 api.example.com
dig +trace api.example.com
dig -x 8.8.8.8
```

Troubleshoot in this order: hostname spelling → resolver configuration → resolver reachability → authoritative record/delegation → TTL/cache → private zone shadowing public DNS → UDP/TCP 53 path → route and listener at the returned IP.

References: [Cloudflare DNS guide](https://www.cloudflare.com/learning/dns/what-is-dns/) · [Google Public DNS](https://developers.google.com/speed/public-dns/docs/using) · [RFC 1034](https://www.rfc-editor.org/rfc/rfc1034) · [RFC 1035](https://www.rfc-editor.org/rfc/rfc1035)

## 9. DHCP and NAT

### DHCP

DHCP automatically provides configuration such as IP address, subnet mask, default gateway, DNS resolver and lease duration.

IPv4 DHCP DORA:
1. Discover
2. Offer
3. Request
4. Acknowledge

Understand leases, renewal, relay agents and DHCP options. DHCPv6 differs; do not assume IPv4 DORA applies unchanged.

### NAT

Network Address Translation changes address information in packets as they traverse a gateway.

- **SNAT:** changes source address.
- **DNAT:** changes destination address.
- **PAT/NAPT:** translates addresses and ports so multiple private clients can share an address.
- **Port forwarding:** maps an external destination to an internal destination.

Know the difference between a public IP, Internet gateway, NAT gateway/service, IPv6 egress-only gateway and private endpoint. A NAT gateway generally enables outbound connectivity for private workloads; it does not automatically make those workloads publicly reachable.

References: [RFC 2131 – DHCP](https://www.rfc-editor.org/rfc/rfc2131) · [Cloudflare – NAT](https://www.cloudflare.com/learning/network-layer/what-is-nat/)

## 10. HTTP, HTTPS and TLS

### HTTP

HTTP is an application-layer request/response protocol. Understand:
- Request method, path, headers and body.
- Response status, headers and body.
- Methods: GET, POST, PUT, PATCH, DELETE, HEAD, OPTIONS.
- Safe and idempotent methods.
- Status codes: 200, 201, 204, 301, 302, 304, 400, 401, 403, 404, 405, 408, 409, 413, 429, 500, 502, 503, 504.
- Headers: Host, Authorization, Content-Type, Accept, Cookie, Set-Cookie, Cache-Control, X-Forwarded-For.
- Cookies, sessions, caching and content negotiation.
- HTTP/1.1, HTTP/2 and HTTP/3 at a practical level.

### HTTPS and TLS

HTTPS is HTTP protected by TLS. TLS provides encryption, integrity and server authentication; mutual TLS (mTLS) can authenticate clients too.

A typical TLS 1.3 handshake, simplified:
1. Client sends ClientHello with supported parameters and key share.
2. Server responds with ServerHello and its key share.
3. Both sides derive handshake keys.
4. Server sends encrypted handshake data, including its certificate and proof of possession of its private key.
5. Client validates certificate chain, hostname and validity.
6. Both sides finish the handshake and exchange encrypted application data.

Exact messages vary with TLS version, resumption and extensions. Do not describe TLS 1.2 as if it were always TLS 1.3.

### Certificates and PKI

Know certificate, public/private key pair, CA, chain of trust, Subject Alternative Name (SAN), hostname validation, expiry, renewal, revocation concepts, CSR, self-signed vs CA-issued certificates, SNI, ALPN, mTLS and certificate rotation.

### Commands

```bash
curl -v https://example.com
curl -I https://example.com
curl -k https://example.com  # diagnostics only: skips certificate verification
openssl s_client -connect example.com:443 -servername example.com
```

Never use `curl -k` as a production fix; it disables certificate verification.

References: [MDN HTTP overview](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview) · [MDN status codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status) · [Cloudflare TLS guide](https://www.cloudflare.com/learning/ssl/what-is-tls/) · [RFC 8446 – TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446)

## 11. Proxies and load balancing

### Forward proxy

Acts on behalf of clients; may provide egress control, filtering, caching or identity-based access.

### Reverse proxy

Sits in front of servers and receives client requests on their behalf. Common capabilities include TLS termination, hostname/path routing, header manipulation, compression, caching, authentication integration and rate limiting. Examples: NGINX, HAProxy, Envoy.

### Load balancing

Distributes requests across backends. Understand:
- Layer 4 vs Layer 7.
- TCP/UDP forwarding vs HTTP-aware routing.
- Round robin, least connections, weighted and consistent-hash approaches.
- Health checks and unhealthy-target removal.
- Connection draining / deregistration delay.
- Session persistence (sticky sessions) and trade-offs.
- TLS termination, passthrough and re-encryption.
- Cross-zone behaviour.
- Source IP preservation and Proxy Protocol.
- Active-active vs active-passive.

### Common HTTP gateway errors

- **502 Bad Gateway:** proxy received an invalid response or could not communicate correctly with an upstream.
- **503 Service Unavailable:** service/target capacity unavailable or service intentionally unavailable.
- **504 Gateway Timeout:** upstream did not respond within configured timeout.

These are clues, not definitive root causes. Inspect proxy logs, target health, network path and application logs.

References: [NGINX reverse proxy guide](https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/) · [AWS Elastic Load Balancing](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/what-is-load-balancing.html)

## 12. Firewalls and network security

Understand:
- Stateful vs stateless filtering.
- Ingress vs egress.
- Allow-list vs deny-list.
- Host firewall vs network firewall.
- Segmentation and security zones.
- Default-deny and least privilege.
- Egress filtering.
- Cloud security groups and network ACLs (provider-specific behaviour).
- WAF vs network firewall.
- IDS vs IPS.
- DDoS protection and rate limiting.
- VPN, private connectivity and Zero Trust principles.

A stateful firewall tracks connection state and generally permits return traffic for an established allowed flow. A stateless ACL evaluates packets independently; return traffic often needs explicit rules.

### Troubleshooting a blocked flow

Check source IP/port, destination IP/port, protocol, forward and return routes, security group/firewall rules, network ACLs, host firewall and application listener.

Do not open `0.0.0.0/0` to all ports as a troubleshooting shortcut.

References: [NIST Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final) · [AWS Security Groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html)

## 13. Linux networking for operations

A 4+ year DevOps engineer should be comfortable diagnosing networking from a Linux host.

### Interfaces and addressing

```bash
ip addr
ip -br addr
ip link
```

### Routes and neighbours

```bash
ip route
ip route get 10.0.2.15
ip neigh
```

### Listening ports and sockets

```bash
ss -lntup
ss -ant
ss -tan state established
lsof -i -P -n
```

### DNS

```bash
cat /etc/resolv.conf
getent hosts example.com
resolvectl status   # on systems using systemd-resolved
dig example.com
```

### Connectivity and path

```bash
ping -c 4 8.8.8.8
traceroute example.com
tracepath example.com
mtr example.com
nc -vz example.com 443
```

ICMP may be blocked or deprioritised. Failed ping alone does not prove TCP service unreachability.

### HTTP and TLS

```bash
curl -v https://example.com
curl -I http://example.com
openssl s_client -connect example.com:443 -servername example.com
```

### Packet capture

```bash
sudo tcpdump -ni any host 10.0.2.15
sudo tcpdump -ni eth0 port 443
sudo tcpdump -ni any 'tcp[tcpflags] & tcp-syn != 0'
```

### Host firewall

Depending on distribution/configuration:

```bash
sudo nft list ruleset
sudo iptables -S
sudo ufw status
```

Do not assume all three are active or that one tool's output fully represents the active firewall.

Also know processes/services (`ps`, `systemctl`, `journalctl`), file descriptors, network namespaces, `/etc/hosts`, `/etc/resolv.conf`, kernel logs (`dmesg`) and time synchronisation (`timedatectl`, chrony/NTP).

References: [Linux ip manual](https://man7.org/linux/man-pages/man8/ip.8.html) · [Linux ss manual](https://man7.org/linux/man-pages/man8/ss.8.html) · [tcpdump manual](https://www.tcpdump.org/manpages/tcpdump.1.html)

## 14. Troubleshooting methodology

Use a repeatable method. Do not randomly change security groups or restart services.

### Layer-by-layer workflow

1. **Define failure:** one user or all users? one endpoint or all endpoints? when did it start? what changed?
2. **Name resolution:** inspect `dig`, `getent` and resolver configuration.
3. **Destination:** verify expected IP and address family (IPv4/IPv6).
4. **Path:** inspect `ip route get`, traceroute/mtr and cloud route tables.
5. **Transport:** test with `nc`, inspect `ss`, TCP handshake and firewall rules.
6. **TLS:** validate chain, SAN/hostname, expiry, SNI and protocol compatibility.
7. **HTTP:** inspect status, headers, proxy/upstream response and timeout.
8. **Application:** check listener, logs, dependencies and resource saturation.
9. **Compare:** healthy vs failing path, AZ, subnet, node, Pod, resolver or target.
10. **Mitigate safely:** preserve evidence, use rollback plan and verify recovery.

### Symptom-to-investigation guide

| Symptom | Investigate |
|---|---|
| NXDOMAIN | Hostname, zone, record and delegation |
| SERVFAIL | Resolver logs, authoritative DNS, DNSSEC and upstream health |
| DNS timeout | Resolver reachability, UDP/TCP 53, firewall and resolver health |
| Connection refused | No listener or active reject |
| Connection timeout | Routing, firewall drops, target health, asymmetric path |
| No route to host | Route, neighbour, local firewall or unreachable response |
| TLS hostname error | SAN/hostname mismatch, SNI, wrong certificate |
| TLS expiry error | Certificate renewal/chain/clock |
| HTTP 401 | Authentication |
| HTTP 403 | Authorisation, policy or WAF |
| HTTP 404 | Path, host routing or missing resource |
| HTTP 429 | Rate limiting/throttling |
| HTTP 502 | Proxy-to-upstream failure or invalid upstream response |
| HTTP 503 | Unavailable service, no healthy targets or overload |
| HTTP 504 | Upstream timeout |
| Intermittent slowness | Packet loss, retransmits, congestion, DNS, saturation or uneven targets |

Collect timestamps/timezone, source/destination IP/port, DNS answer, route and firewall decisions, TCP result, TLS details, HTTP status/request ID/latency, target health, application/system logs and packet capture when justified.

**Operational discipline:** change one variable at a time where possible, avoid broad firewall changes, protect packet captures, and verify from the same source path that failed.

## 15. AWS networking

Learn the underlying concepts first, then map them to AWS.

### VPC fundamentals

- VPC CIDR and subnet CIDRs.
- Public vs private subnets (based on routing, not just naming).
- Availability Zones and subnet placement.
- Route tables and longest-prefix matching.
- Internet Gateway (IGW), NAT Gateway and Elastic IP.
- Security Groups (stateful) and Network ACLs (stateless).
- VPC DNS attributes and DHCP options.
- VPC Flow Logs.

### Traffic paths to draw

- Internet → IGW → public subnet → public load balancer.
- Private EC2 → NAT Gateway → IGW → Internet.
- Public application tier → private RDS.
- VPC → VPC peering.
- VPC → Transit Gateway → other VPCs/on-premises.
- VPC → Site-to-Site VPN.
- VPC → Direct Connect.
- Workload → VPC endpoint / AWS PrivateLink.

### VPC endpoints

- Gateway endpoints: supported services such as S3 and DynamoDB.
- Interface endpoints: ENIs backed by PrivateLink for supported services.
- Understand private DNS, endpoint policies, security groups and route/DNS implications.

### Load balancing

- ALB: Layer 7 HTTP/HTTPS-aware routing.
- NLB: Layer 4 TCP/UDP/TLS use cases.
- GWLB: deployment/scaling of network appliances.
- Target groups, health checks, listeners, cross-zone behaviour and client IP considerations.

### Route 53 and DNS

Public/private hosted zones, A/AAAA/CNAME/alias records, alias vs CNAME, health checks, simple/weighted/latency/failover/geolocation/geoproximity/multivalue routing policies, Resolver inbound/outbound endpoints and forwarding rules for hybrid DNS.

### Hybrid and multi-account connectivity

Transit Gateway, VPC peering limitations (including non-transitive peering), Site-to-Site VPN, Direct Connect, PrivateLink, centralised egress/inspection, CIDR overlap planning and route propagation.

### AWS troubleshooting tools

VPC Flow Logs, Reachability Analyzer, Network Access Analyzer, route-table inspection, security group/NACL review, load balancer target health/access logs and Route 53 query logging.

References:
- [AWS VPC User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
- [AWS route tables](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Route_Tables.html)
- [AWS Security Groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html)
- [AWS Network ACLs](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html)
- [Route 53 Developer Guide](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html)
- [Reachability Analyzer](https://docs.aws.amazon.com/vpc/latest/reachability/what-is-reachability-analyzer.html)
- [AWS networking essentials](https://aws.amazon.com/getting-started/aws-networking-essentials/)

## 16. Azure and Google Cloud networking

You do not need every provider feature at the same depth. Understand equivalent building blocks and provider-specific differences.

### Azure

- Virtual Network (VNet) and subnet.
- VNet peering and global VNet peering.
- Network Security Groups (NSGs).
- User Defined Routes (UDRs) and route tables.
- Azure Firewall and NAT Gateway.
- Load Balancer (Layer 4) vs Application Gateway (Layer 7).
- Azure DNS and Private DNS zones.
- Private Link/private endpoints.
- VPN Gateway and ExpressRoute.
- Network Watcher, Connection Troubleshoot and effective routes.

Read: [Azure Virtual Network](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-overview)

### Google Cloud

- VPC networks and subnets (VPC is global; subnet resources are regional).
- Firewall rules and hierarchical firewall policies.
- Routes and Cloud Router.
- Cloud NAT.
- VPC Network Peering and Shared VPC.
- Cloud Load Balancing.
- Cloud DNS and private zones.
- Private Service Connect.
- Cloud VPN and Cloud Interconnect.
- Connectivity Tests and VPC Flow Logs.

Read: [Google Cloud VPC overview](https://cloud.google.com/vpc/docs/overview)

### Conceptual mapping

| Concept | AWS | Azure | Google Cloud |
|---|---|---|---|
| Isolated network | VPC | VNet | VPC network |
| Subnet scope | AZ-specific | Regional VNet subnet | Regional |
| Workload filtering | Security Groups / NACLs | NSG / Firewall | VPC firewall rules |
| NAT egress | NAT Gateway | NAT Gateway | Cloud NAT |
| Private service connectivity | PrivateLink / VPC endpoints | Private Link | Private Service Connect |
| DNS | Route 53 / Resolver | Azure DNS / Private DNS | Cloud DNS |
| Hybrid connectivity | VPN / Direct Connect | VPN Gateway / ExpressRoute | Cloud VPN / Cloud Interconnect |
| Network hub | Transit Gateway | Virtual WAN / hub VNet | Network Connectivity Center |

This is a conceptual mapping, not a claim that the products behave identically.

## 17. Docker networking

### Core concepts

Understand container network namespaces, veth pairs, Linux bridges, port publishing, host-to-container forwarding, NAT/masquerading, container DNS and overlay networks.

### Common Docker drivers

| Driver | Typical use |
|---|---|
| bridge | Default network model for standalone containers on one Docker host |
| host | Container shares host network namespace |
| none | No normal external network connectivity configured |
| overlay | Multi-host container networking in supported orchestration setups |
| macvlan | Container appears on physical network with its own MAC address |

### Commands

```bash
docker network ls
docker network inspect bridge
docker inspect <container>
docker port <container>
docker exec -it <container> sh
```

### Troubleshooting questions

- Is the container attached to the expected network?
- Is the process listening on `0.0.0.0` or only `127.0.0.1`?
- Is the port published?
- Can containers resolve each other's names?
- Are host firewall rules or network policies blocking traffic?
- Is the application binding to the correct interface?

Read: [Docker networking overview](https://docs.docker.com/engine/network/)

## 18. Kubernetes networking

Kubernetes networking is a major DevOps interview area. Learn it after Linux, IP routing, DNS, TCP and container networking.

### Network model and components

- Every Pod gets its own IP address.
- Containers in the same Pod share a network namespace and can communicate over localhost.
- Pods should be able to communicate with other Pods according to the cluster network implementation and policies.
- **CNI:** plugin integration for Pod networking.
- **kube-proxy:** commonly implements Service virtual IP forwarding rules; some network implementations replace or avoid it.
- **CoreDNS:** cluster DNS service.
- **Pod CIDR and Service CIDR.**
- **EndpointSlices:** backend endpoint information for Services.
- **NetworkPolicy:** traffic policy; enforced only if supported by the network plugin.
- **Ingress:** HTTP(S) routing API requiring an ingress controller.
- **Gateway API:** newer traffic-routing APIs implemented by a controller/gateway provider.

### Service types

| Type | Purpose |
|---|---|
| ClusterIP | Internal stable virtual IP |
| NodePort | Exposes a service through a port on cluster nodes |
| LoadBalancer | Requests load-balancer integration, depending on provider |
| ExternalName | DNS CNAME-style mapping to an external name |

### Kubernetes DNS

Understand Pod resolver configuration, CoreDNS, Service DNS names such as `service.namespace.svc.cluster.local` (cluster domain can vary), headless Services, Pod DNS policies and `dnsConfig`, search domains and `ndots`, forwarding configuration, caching and CoreDNS scaling.

### Traffic flows to draw

1. Pod → Pod on same node.
2. Pod → Pod on different nodes.
3. Pod → ClusterIP Service → Endpoint Pod.
4. Pod → external Internet endpoint.
5. External client → cloud load balancer → Service/Pod (implementation-dependent).
6. Pod → internal service by DNS name.
7. Pod → external database through private network connectivity.

### Troubleshooting commands

```bash
kubectl get pods -A -o wide
kubectl get svc -A
kubectl get endpointslices -A
kubectl get networkpolicy -A
kubectl get pods -n kube-system
kubectl logs -n kube-system deploy/coredns
kubectl describe pod <pod> -n <namespace>
kubectl exec -it <pod> -- sh
```

Inside a diagnostic container, if tools are installed:

```bash
cat /etc/resolv.conf
nslookup kubernetes.default
getent hosts my-service.my-namespace
nc -vz my-service.my-namespace 8080
curl -v http://my-service.my-namespace:8080
```

### Common failure areas

CoreDNS unavailable/misconfigured; wrong Service selector or no ready endpoints; incorrect targetPort; process listening on wrong interface/port; NetworkPolicy block; CNI agent or node routing failure; MTU mismatch; kube-proxy/dataplane issue; Ingress/Gateway controller or load balancer health; node/cloud firewall or route; Pod IP exhaustion.

References:
- [Kubernetes cluster networking](https://kubernetes.io/docs/concepts/cluster-administration/networking/)
- [Kubernetes Services](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Kubernetes DNS](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/)
- [Kubernetes Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)
- [CNI specification](https://github.com/containernetworking/cni)

## 19. Observability and packet analysis

### What to observe

- DNS lookup latency and error rate.
- TCP connection success/failure and retransmissions.
- Packet loss, latency and jitter.
- Network throughput and interface drops/errors.
- Load balancer request count, target response time and unhealthy hosts.
- HTTP 4xx/5xx rate and latency percentiles.
- Connection count, pool saturation and ephemeral port usage.
- NAT gateway port allocation/errors and data processing.
- Flow logs and firewall denies.

### Tools

| Tool | Use |
|---|---|
| tcpdump | Capture packets from interfaces |
| Wireshark | GUI packet inspection |
| tshark | CLI packet analysis |
| mtr | Combined path and loss/latency view |
| iperf3 | Throughput test between endpoints |
| ss | Socket and connection state |
| VPC Flow Logs | AWS network flow metadata |
| Prometheus/Grafana | Metrics and dashboards |
| OpenTelemetry | Distributed telemetry framework |

### Packet capture filters

```bash
sudo tcpdump -ni any port 53
sudo tcpdump -ni any tcp port 443
sudo tcpdump -ni any host 10.0.1.10
sudo tcpdump -ni any 'tcp[tcpflags] & tcp-syn != 0'
sudo tcpdump -ni any host 10.0.1.10 -w capture.pcap
```

Captures may contain sensitive data. Use least-privilege access, limited capture windows and secure storage.

References: [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) · [Prometheus](https://prometheus.io/docs/introduction/overview/) · [OpenTelemetry](https://opentelemetry.io/docs/)

## 20. Production design and reliability

A 4+ year engineer should reason about trade-offs, failure domains and operational consequences.

### Resilience

- Multi-AZ design and failure-domain isolation.
- Redundant network paths and gateways.
- Health checks and failover.
- Connection draining.
- DNS-based failover limitations and TTL.
- Retries with exponential backoff and jitter.
- Timeouts at every network hop.
- Circuit breakers and bulkheads.
- Graceful degradation.

### Capacity and performance

- Bandwidth vs throughput.
- Latency budgets and tail latency.
- Packet loss and retransmission.
- MTU and path MTU discovery.
- TCP congestion and connection reuse.
- Keepalive and idle timeouts.
- Connection pooling.
- Ephemeral port exhaustion.
- NAT connection/port capacity.
- Load balancer/proxy capacity.
- DNS query volume and caching.

### Security and governance

- Segmentation and least privilege.
- Private service connectivity.
- Controlled ingress and egress.
- Centralised inspection and logging.
- Certificate/key rotation.
- DNS security and domain ownership.
- Network change reviews and infrastructure as code.
- Audit trails and rollback plans.

Be able to justify:
- Why a database should not be publicly reachable.
- Why app and database tiers use separate network/security boundaries.
- Why NAT is needed and what it does not do.
- When to use peering vs a transit hub.
- When to use a private endpoint instead of public egress.
- How to avoid overlapping CIDRs in a growing organisation.
- How to keep service available during an AZ/target failure.
- How to troubleshoot asymmetric routing.

## 21. Hands-on labs

Use small instances and clean up billable resources after testing.

1. **Linux inspection:** inspect interfaces, addresses, routes, neighbours, sockets and DNS; test DNS, TCP and HTTP separately.
2. **Subnetting/routing:** design VPC CIDRs and non-overlapping subnets; explain route selection and test subnet connectivity.
3. **DNS investigation:** inspect A/AAAA/CNAME/MX/TXT/NS; compare recursive and authoritative answers; observe TTL; diagnose NXDOMAIN/SERVFAIL.
4. **TCP/packet capture:** run a simple HTTP server; connect with `curl` and `nc`; capture SYN/SYN-ACK/ACK; compare open, closed and dropped ports.
5. **HTTPS/certificates:** inspect a certificate with `openssl s_client`; test hostname mismatch safely; explain chain validation and SNI.
6. **Reverse proxy/load balancing:** run two backends behind NGINX/HAProxy; configure routing and health checks; stop one backend and observe.
7. **AWS VPC:** public/private subnets across two AZs, public load balancer, private app and database, least-privilege security groups, Flow Logs and Reachability Analyzer.
8. **Private DNS:** create a private zone; test resolution from associated and unassociated networks; investigate forwarding.
9. **Docker:** create a user-defined bridge; test container name resolution and port publishing; inspect namespaces/routes.
10. **Kubernetes:** deploy two apps and a ClusterIP Service; test DNS; inspect EndpointSlices; apply a NetworkPolicy; inspect CoreDNS.
11. **Incident simulation:** break one item at a time—DNS record, route, firewall, listener, Service selector, target health, certificate hostname or NetworkPolicy—and write an incident report.

For every lab document: **symptom → scope/impact → evidence → root cause → fix/rollback → verification → prevention**.

## 22. 4+ year interview scenarios

Practise explaining the investigation, not just naming a possible cause.

### DNS and connectivity
1. A domain resolves on your laptop but not on an EC2 instance. How do you investigate?
2. DNS returns the correct IP, but the application times out. What next?
3. A DNS change was made, but some clients still receive the old IP. Why?
4. Difference between NXDOMAIN, SERVFAIL and DNS timeout?
5. How would you debug private DNS resolution across two VPCs?

### TCP, TLS and HTTP
6. `ping` works but `curl` fails. What does that prove—and not prove?
7. TCP connects, but HTTPS fails. Which layers do you inspect?
8. Causes of connection refused vs connection timeout?
9. Explain TLS handshake and certificate-error debugging.
10. Users receive intermittent 502/503/504. How do you isolate the failing hop?

### Routing and cloud
11. An EC2 in a private subnet cannot access the Internet. Walk through the route and NAT path.
12. Two VPCs are peered, but one workload cannot reach the other. What do you check?
13. How would you connect on-premises to a cloud VPC securely?
14. How do security groups differ from stateless network ACLs?
15. How would you diagnose asymmetric routing?

### Kubernetes and containers
16. A Pod cannot resolve a Kubernetes Service name. How do you troubleshoot?
17. A Service exists but has no working endpoints. What do you inspect?
18. Pods on one node communicate, but cross-node Pod traffic fails. What do you investigate?
19. A NetworkPolicy was applied and communication stopped. How do you prove it?
20. An Ingress returns 502 while Pods are healthy. Which layers do you inspect?

### Production judgement
21. Design network segmentation for a three-tier application.
22. Avoid a single point of failure in network connectivity.
23. Which metrics/logs detect network degradation?
24. How do you make a network change safely in production?
25. Describe a network incident you diagnosed, including evidence, impact, mitigation and prevention.

**Suggested answer structure:** identify the layer and plausible causes → state evidence/commands → isolate the fault → propose a safe fix → explain validation and prevention. Do not claim a root cause before evidence supports it.

## 23. Readiness checklist

Mark an item complete only when you can explain it and demonstrate it.

### Fundamentals
- [ ] Explain OSI/TCP-IP and encapsulation.
- [ ] Explain MAC, ARP/NDP, switching and VLANs.
- [ ] Calculate CIDR ranges and identify overlapping networks.
- [ ] Explain routing, default gateways and longest-prefix match.
- [ ] Compare TCP, UDP and QUIC.

### DNS, web and security
- [ ] Draw a complete DNS recursive lookup.
- [ ] Explain common DNS records, TTL, caching and response outcomes.
- [ ] Explain DHCP DORA, NAT, SNAT and DNAT.
- [ ] Explain HTTP methods/status codes and HTTPS/TLS.
- [ ] Explain certificates, SAN, SNI, ALPN and mTLS.
- [ ] Compare stateful and stateless firewalls.

### Linux and troubleshooting
- [ ] Inspect IPs, routes, neighbours, sockets and DNS.
- [ ] Use `dig`, `curl`, `nc`, `ss`, `ip`, `traceroute` and `tcpdump`.
- [ ] Distinguish DNS failure, routing failure, firewall drop, refused port and application failure.
- [ ] Diagnose 502, 503 and 504 without assuming the cause.
- [ ] Write an incident report with evidence and prevention.

### Cloud and platforms
- [ ] Explain AWS VPC, subnet, route table, IGW, NAT, SG and NACL.
- [ ] Explain VPC peering, Transit Gateway, VPN, Direct Connect and endpoints.
- [ ] Explain ALB vs NLB and Route 53 public/private DNS.
- [ ] Map networking concepts to Azure and Google Cloud.
- [ ] Explain Docker bridge, port publishing and network namespaces.
- [ ] Explain Kubernetes Pod networking, Services, CoreDNS, CNI and NetworkPolicy.

### Production readiness
- [ ] Design a multi-AZ application network.
- [ ] Explain failure domains, redundancy, timeouts and retries.
- [ ] Identify risks from overlapping CIDRs, MTU, asymmetric routing and port exhaustion.
- [ ] Use logs, metrics and packet captures to support a diagnosis.
- [ ] Explain a safe network change, rollback and post-change validation.

## 24. Reference links

### Core networking and protocols
- [Cloudflare Learning Center](https://www.cloudflare.com/learning/)
- [Cisco Networking Academy](https://www.netacad.com/courses/networking)
- [IANA Port Registry](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml)
- [RFC Editor](https://www.rfc-editor.org/)
- [RFC 1918 – Private IPv4](https://www.rfc-editor.org/rfc/rfc1918)
- [RFC 4632 – CIDR](https://www.rfc-editor.org/rfc/rfc4632)
- [RFC 9293 – TCP](https://www.rfc-editor.org/rfc/rfc9293)
- [RFC 8446 – TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446)

### DNS and web
- [Cloudflare DNS Learning Center](https://www.cloudflare.com/learning/dns/what-is-dns/)
- [Google Public DNS](https://developers.google.com/speed/public-dns)
- [MDN HTTP Guide](https://developer.mozilla.org/en-US/docs/Web/HTTP)
- [Let's Encrypt documentation](https://letsencrypt.org/docs/)

### Linux and packet analysis
- [Linux man-pages](https://man7.org/linux/man-pages/)
- [iproute2](https://wiki.linuxfoundation.org/networking/iproute2)
- [tcpdump](https://www.tcpdump.org/)
- [Wireshark documentation](https://www.wireshark.org/docs/)

### Cloud
- [AWS VPC User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
- [AWS Route 53 Developer Guide](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html)
- [Azure Virtual Network](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-overview)
- [Google Cloud VPC](https://cloud.google.com/vpc/docs/overview)
- [Google Cloud DNS](https://cloud.google.com/dns/docs/overview)

### Containers and Kubernetes
- [Docker networking](https://docs.docker.com/engine/network/)
- [Kubernetes networking](https://kubernetes.io/docs/concepts/cluster-administration/networking/)
- [Kubernetes Services](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Kubernetes DNS](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/)
- [Kubernetes NetworkPolicy](https://kubernetes.io/docs/concepts/services-networking/network-policies/)

---

## Suggested study order

1. Networking basics, OSI, Ethernet, IP addressing and subnetting.
2. Routing, TCP/UDP, ports and NAT.
3. DNS in depth.
4. HTTP, TLS, certificates, proxies and load balancing.
5. Linux networking commands and packet analysis.
6. Firewalls and systematic troubleshooting.
7. AWS networking, then Azure/GCP equivalents.
8. Docker networking, then Kubernetes networking.
9. Production design, incident scenarios and interview practice.

**Final principle:** For a 4+ year DevOps/SRE role, the target is not to memorise every protocol field. The target is to trace a request end to end, identify which layer is failing, collect evidence, fix it safely, and explain how you would prevent recurrence.
