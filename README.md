# Ashley "Patience" Hopkins | Cloud & Network Engineering Portfolio

I am a WGU Cloud and Network Engineering student on the AWS track, building toward network and cloud engineering roles with a growing focus on network automation, Python, and security-aware infrastructure.

I learn best by building systems, breaking them in controlled ways, and tracing the evidence until I understand what actually happened.

## Featured Projects

### [LastKnownGood](https://github.com/PatienceEnoch/last-known-good)

A local first Linux network troubleshooting and observability system that captures known good state, detects meaningful changes, correlates evidence into likely root causes, tracks incidents through recovery, and preserves evidence even when cloud connectivity is unavailable.

In an isolated Docker lab, LastKnownGood diagnosed a missing default route and verified that approval-gated recovery restored the known-good route. [Validation record](https://github.com/PatienceEnoch/last-known-good/blob/main/docs/validation-status.md)

Current architecture includes:

- Python CLI and automated tests
- Docker based failure injection
- Terraform managed AWS infrastructure
- Private S3 evidence storage
- CloudWatch metrics, logs, and dashboarding
- Deterministic evidence redaction
- Approval gated remediation
- Post change verification and rollback
- GitHub Actions validation

### [Mini Internet](https://github.com/PatienceEnoch/mini-internet)

A three router FRRouting lab using three private autonomous systems.

I built it to observe BGP path selection and failover directly. The lab includes a controlled A to C link failure, an alternate route through B, and a timer comparison between default BGP behavior and shorter 3/9 second timers.

In two manual runs, the shorter timer settings reduced lost ping replies from 176 to 7. Both runs recovered through the third router. [Failover comparison](https://github.com/PatienceEnoch/mini-internet#timer-comparison-during-failure)

### [Site to Site IPsec VPN Lab](https://github.com/PatienceEnoch/Ubuntu-virtual-network-lab/blob/main/docs/local-site-to-site-ipsec-validation.md)

A routed Linux VPN lab connecting an Ubuntu client network to a simulated cloud network through strongSwan IKEv2/IPsec.

I validated the complete path across routing, NAT exemption, XFRM policy/state, encryption, forwarding, ARP, tcpdump, return routing, network namespaces, and reboot persistence. The finished build passes end to end traffic from `10.10.10.10` to `10.20.0.10` with 0% packet loss after rebooting both gateway sides.

### [Software-Defined Networking Lab](https://github.com/PatienceEnoch/software-defined-networking-lab)

I used Python and RESTCONF to deploy an OpenFlow drop rule through OpenDaylight. The switch counted five matching ICMP packets, and the PC2-to-PC1 ping recovered from 0/5 to 5/5 replies after rollback.

[Firewall test and rollback](https://github.com/PatienceEnoch/software-defined-networking-lab#policy-and-results)

### [Tiny CNI](https://github.com/PatienceEnoch/tiny-cni)

I built a Python tool that connects Linux network namespaces through veth pairs and a bridge, assigns IPv4 addresses, and checks endpoint health. In the lab, a namespace resolved DNS and completed an HTTPS request with HTTP/2 200.

[Development lab results](https://github.com/PatienceEnoch/tiny-cni#checked-in-the-development-lab)

## Supporting Projects

### [Shipment Tracker](https://github.com/PatienceEnoch/shipment-tracker)

A Python/FastAPI workflow application that tracks whether a sales order receives a shipping label and whether the carrier actually acquires the package within the expected time window.

It includes persistent state, overdue alerts, deduplication, API endpoints, a browser dashboard, and automated tests. FedEx possession events are simulated.

### [Tor Middle Relay](https://github.com/PatienceEnoch/TOR_Relay)

A documented non exit Tor middle relay focused on Linux service administration, TCP/IP, ports, logging, and traffic validation.

## Network Automation Direction

I am deliberately building stronger Python fundamentals around networking problems: collecting and comparing network state, validating behavior, working with structured data, testing automation, and designing safe remediation workflows.

LastKnownGood is the clearest example of this direction today. It takes a troubleshooting process that would normally involve several separate tools and turns it into a repeatable workflow with evidence collection, diagnosis, approval-gated remediation, verification, and rollback.

As I continue through Python and CCNA coursework, I plan to add smaller network-automation exercises that show the progression from fundamentals to practical infrastructure tooling.

## Architecture Journal

My [Cloud Network Architecture Journal](https://github.com/PatienceEnoch/Cloud-Network-Architecture-Journal) contains the engineering lessons behind the projects, including:

- BGP path selection and convergence
- Failure domains
- Local first observability
- Guarded remediation and rollback
- Distributed systems
- Cloud architecture
- Network failure analysis

> A backup path is architecture. Recovery time is behavior.

## Technical Skills

- **Networking:** TCP/IP, IPv4, subnetting, DNS, DHCP, NAT, VLANs, routing, BGP, firewalls, IKEv2/IPsec, strongSwan, XFRM, packet analysis
- **Linux:** Ubuntu, systemd, Bash, SSH, services, permissions, logs, network namespaces, veth pairs, troubleshooting
- **Cloud & Infrastructure:** AWS, VPC networking, S3, CloudWatch, IAM, Terraform
- **Network Automation & Development:** Python, JSON, CLI tooling, state collection, validation, testing, FastAPI, pytest, Ruff, GitHub Actions
- **Containers:** Docker, Docker Compose
- **Security:** access control, evidence protection, dependency auditing, secure by default design

## Education & Certifications

**Western Governors University**  
B.S. Cloud and Network Engineering, AWS Track, in progress

- CompTIA Network+
- CompTIA A+
- LPI Linux Essentials
- ITIL 4 Foundation
- CompTIA IT Fundamentals

## Current Direction

I am currently focused on CCNA concepts, AWS networking, BGP and routing behavior, Python for network automation, network observability, and hybrid cloud connectivity.

The next major architecture build is a simulated on premises environment connected to AWS, followed by Transit Gateway, segmented VPCs, Terraform automation, and observability.

## Contact

- [GitHub](https://github.com/PatienceEnoch)
- [LinkedIn](https://www.linkedin.com/in/ashley-hopkins-432244329/)
- [Cloud Network Architecture Journal](https://github.com/PatienceEnoch/Cloud-Network-Architecture-Journal)
