# AWS Networking Best Practices

Best-practice summary for five AWS networking and network security services:

1. [AWS Network Firewall](#1-aws-network-firewall)
2. [Amazon Route 53 Resolver DNS Firewall](#2-amazon-route-53-resolver-dns-firewall)
3. [AWS Cloud WAN](#3-aws-cloud-wan)
4. [AWS Transit Gateway](#4-aws-transit-gateway)
5. [AWS Direct Connect](#5-aws-direct-connect)

Also see [How the services fit together](#how-the-services-fit-together) and [References](#references).

> Verify quotas, pricing, and feature availability against current AWS documentation before making design decisions. Limits change over time.

---

## 1. AWS Network Firewall

A managed, stateful and stateless network firewall and intrusion prevention service deployed into VPC subnets through firewall endpoints (Gateway Load Balancer based).

### Architecture links
- <a href="https://docs.aws.amazon.com/network-firewall/latest/developerguide/what-is-aws-network-firewall.html" target="_blank" rel="noopener noreferrer">What is AWS Network Firewall</a>
- <a href="https://docs.aws.amazon.com/network-firewall/latest/developerguide/architectures.html" target="_blank" rel="noopener noreferrer">Common firewall architectures and route table layouts</a>
- <a href="https://aws.amazon.com/blogs/networking-and-content-delivery/deployment-models-for-aws-network-firewall/" target="_blank" rel="noopener noreferrer">Deployment models for AWS Network Firewall (blog)</a>
- <a href="https://docs.aws.amazon.com/vpc/latest/tgw/transit-gateway-appliance-scenario.html" target="_blank" rel="noopener noreferrer">Transit Gateway centralized appliance (inspection VPC) scenario</a>

### Architecture
- Deploy a **dedicated firewall subnet per Availability Zone** (small, e.g. /28). Do not place other resources in it.
- Deploy endpoints in **every AZ in use** and keep traffic **AZ-local** to avoid cross-AZ charges and cross-AZ failure dependencies.
- For multi-VPC designs, use a **centralized inspection VPC** attached to Transit Gateway (or Cloud WAN) with **appliance mode enabled** on the attachment, so both directions of a flow use the same AZ endpoint.
- Use the **distributed model** (a firewall per VPC) when teams need independent policies. Use the **centralized model** when you need uniform policy and lower operational overhead.
- Consider **Transit Gateway-native firewall attachments** to remove manual subnet and route table management for inspection VPCs, where available.
- Design route tables explicitly (workload subnet → firewall endpoint → IGW/NAT, and the symmetric return path through an ingress route table).

### Guidance from the AWS Security Services Best Practices guide

Source: <a href="https://aws.github.io/aws-security-services-best-practices/guides/network-firewall/" target="_blank" rel="noopener noreferrer">Network Firewall best practices guide</a> and its <a href="https://aws.github.io/aws-security-services-best-practices/guides/network-firewall/quick-reference/docs/" target="_blank" rel="noopener noreferrer">quick reference</a>. Where this conflicts with the general bullets below, follow this list.

**Where it fits**
- Network Firewall is used most for egress filtering, then east-west (inter-VPC) inspection, then ingress.
- For HTTP/HTTPS ingress, use AWS WAF. Use Network Firewall for non-HTTP ingress (SMTP, custom TCP, database protocols).
- Layer the controls: WAF on every public web endpoint, DNS Firewall on every VPC, gateway VPC endpoints for S3 and DynamoDB, Network Firewall for egress filtering, IPS/IDS and east-west inspection, and least-privilege security groups on every resource.

**Deployment architecture**
- Centralize inspection for multi-account environments. Use the native Transit Gateway attachment for new deployments.
- Deploy an endpoint in every AZ with workloads, and route each subnet to the endpoint in its own AZ. This avoids cross-AZ data transfer charges.
- Put the NAT gateway in the same network path as the firewall. NAT gateway hourly and data processing charges are then waived one-for-one against Network Firewall charges.
- Use gateway VPC endpoints for S3 and DynamoDB. They are free and keep that traffic out of firewall data processing.
- Manage a centralized deployment with IaC. Use AWS Firewall Manager when firewalls are distributed across many accounts and VPCs.

**Firewall policy**
- Use **Strict rule ordering**. Do not use Action Order, which makes pass rules win over drop rules regardless of where you placed them.
- Set stateless default actions to **Forward to stateful rule groups**, and do all filtering in the stateful engine.
- Select **Application drop established (server-directed only)** and **Application alert established (server-directed only)** together as default actions. The application variant waits for the TLS SNI or HTTP host header, which domain filtering needs.
- Set `$HOME_NET` at the policy level to all RFC 1918 ranges (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`). The default covers only the firewall's own VPC CIDR.
- Set the **stream exception policy to Reject**. The client gets a TCP RST and reconnects, and the new connection is fully inspected.

**Rules**
- Write custom Suricata rules as plain text so they work with version control and IaC.
- Put a `flow:` keyword on every stateful rule whose protocol is `tcp` or `ip`. Without it, Suricata matches on the first packet and applies that action for the life of the flow. This is the most common cause of rules that seem to evaluate out of order.
- Implement a **domain allowlist for egress**: permit the domains your workloads need and block the rest.
- Consolidate custom rules into as few rule groups as possible, ideally one, with spare capacity. The limit of 20 stateful rule groups is shared with managed rule groups, and capacity is fixed at creation.
- Deploy new blocking rules as **alert** first, then switch to drop or reject after validating against real traffic.

**AWS managed rules**
- Enable **Active Threat Defense** and the **domain and IP reputation** rule groups on every policy.
- Start with the Botnet, Malware, and Exploits threat signature groups.
- Deploy managed groups in alert mode first, then move to drop. Start with Active Threat Defense and the reputation lists.

**Logging and monitoring**
- Publish alert logs and flow logs to separate log groups or S3 prefixes.
- Alarm on `StreamExceptionPolicyPackets`, `DroppedPackets`, `RejectedPackets`, and `TLSErrors`.
- Enable **Traffic Analysis Mode** before building your first domain allowlist. It gives you 30 days of observed HTTP and HTTPS domains.

### Rules and policies
- Use a **default-deny** posture: set the stateful default action to drop (strict rule order) and allow only what is needed.
- Use **strict rule order** for predictable evaluation. Order pass rules before drop rules.
- Use **domain list rules** (HTTP Host / TLS SNI) for egress filtering to known destinations.
- Enable **AWS managed rule groups** (threat signatures, botnet C2, malware domains) and add custom **Suricata-compatible** rules for specific needs.
- Use **TLS inspection** only where required. It adds cost and latency and requires certificate management through AWS Certificate Manager.
- Use **rule variables** (`HOME_NET`, IP sets) to keep rules reusable across environments.
- Keep **stateless rules** minimal (for example, fast-forward or drop on known patterns) and send everything else to the stateful engine.
- Set the **stream exception policy to Reject** (see the guide summary above).

### Logging and monitoring
- Enable **alert and flow logs** to S3, CloudWatch Logs, or Kinesis Data Firehose. Alert logs are required to see what rules matched.
- Alarm on CloudWatch metrics: `DroppedPackets`, `PassedPackets`, `ReceivedPackets`, and rule evaluation errors.
- Analyze logs with Athena or OpenSearch. Review dropped traffic before tightening rules.

### Operations
- Manage firewall policy and rules with **infrastructure as code** (CloudFormation, CDK, Terraform) and deploy through CI/CD.
- Test rule changes in a non-production firewall or in alert-only mode first.
- Use **AWS Firewall Manager** to apply policies consistently across accounts and organizations.
- Enable **deletion protection**, **subnet change protection**, and **policy change protection** on production firewalls.
- Track **rule group capacity**. It cannot be changed after creation, so size groups with headroom.
- Plan for scale. Endpoints scale automatically, but monitor throughput and the cost of data processing.

---

## 2. Amazon Route 53 Resolver DNS Firewall

Filters outbound DNS queries from VPCs resolved through Route 53 Resolver. It blocks access to malicious domains and stops DNS-based exfiltration.

### Architecture links
- <a href="https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver-dns-firewall-overview.html" target="_blank" rel="noopener noreferrer">How Route 53 Resolver DNS Firewall works</a>
- <a href="https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver-dns-firewall.html" target="_blank" rel="noopener noreferrer">Route 53 Resolver DNS Firewall</a>
- <a href="https://aws.github.io/aws-security-services-best-practices/guides/dns-firewall/" target="_blank" rel="noopener noreferrer">DNS Firewall best practices guide</a>

### Guidance from the AWS Security Services Best Practices guide

Source: <a href="https://aws.github.io/aws-security-services-best-practices/guides/dns-firewall/" target="_blank" rel="noopener noreferrer">DNS Firewall best practices guide</a>.

- Use **AWS managed domain lists** as the first line of defense. AWS keeps them updated.
- Use **DNS Firewall Advanced** rule groups to detect DNS tunneling and domain generation algorithms (DGAs).
- Use **AWS Firewall Manager** to deploy rules consistently across the organization and to protect new VPCs automatically.
- Enable **DNS query logging** to CloudWatch Logs or S3 for investigation, threat hunting, and traffic analysis. Set log retention.
- Filter at the DNS layer first. Blocking early reduces data processing costs on downstream controls such as Network Firewall.
- Deploy DNS Firewall on **every VPC** whose workloads use the VPC `.2` Resolver. Queries to the `.2` Resolver use a dedicated path that Network Firewall endpoints do not see.
- Limits to plan for: DNS Firewall only filters DNS queries. It cannot block connections to hardcoded IPs or bypass via DNS-over-HTTPS, so pair it with Network Firewall.
- Setup order: create a rule group, add managed lists and Advanced rules, add custom domain lists and rules (`ALLOW`, `ALERT`, `BLOCK`), then associate the rule group with VPCs.

### Design
- **Associate rule groups with every VPC**, including new ones. Automate this with Firewall Manager or IaC so no VPC is missed.
- Share rule groups across accounts with **AWS RAM**.
- Use **AWS managed domain lists** (malware and botnet C2 domains, and the aggregate threat list) as a baseline.
- Enable **DNS Firewall Advanced** for detection of DNS tunneling and domain generation algorithm (DGA) threats, where it fits your needs.
- Use **custom domain lists** for organization-specific allow and block entries. Use wildcards (`*.example.com`) carefully.
- For **allow-list (default-deny)** designs, create an `ALLOW` rule for approved domains at lower priority numbers and a `BLOCK` rule for `*` after it.
- Remember that DNS Firewall only inspects queries that go through the **VPC Resolver**. Block direct DNS (UDP/TCP 53) and DNS over TLS (TCP 853) to the internet with security groups, NACLs, or Network Firewall, so workloads cannot bypass it.
- Consider also blocking or inspecting DNS over HTTPS (443) to known public resolvers using Network Firewall domain rules.

### Rules and actions
- Start with **`ALERT`** to measure impact, then move to **`BLOCK`**.
- Choose a block response (`NODATA`, `NXDOMAIN`, or `OVERRIDE` with a sinkhole) that suits your investigation workflow. `OVERRIDE` to a sinkhole helps identify infected hosts.
- Keep rule **priorities** with gaps (for example, 100, 200, 300) so you can insert rules later.
- Set **fail-open or fail-closed** per VPC using the firewall fail-open configuration. Fail-closed is more secure but can affect availability if the firewall cannot evaluate a query.

### Logging and monitoring
- Enable **Resolver query logging** for the VPC and send it to S3, CloudWatch Logs, or Firehose. Logs show the firewall action, rule group, and domain.
- Alarm on spikes in blocked queries per VPC or per instance.
- Combine with **GuardDuty** (DNS log findings) for threat detection.

### Hybrid DNS
- DNS Firewall applies to queries resolved by Route 53 Resolver, including queries forwarded through **Resolver outbound endpoints**. Inbound queries from on-premises through inbound endpoints are also evaluated. Check current documentation for the exact behavior of your configuration.
- Use **Resolver endpoints in at least two AZs** and size ENIs for query volume.
- Consider **Route 53 Profiles** to share DNS settings (private hosted zones, Resolver rules, DNS Firewall rule groups) across many VPCs and accounts.

---

## 3. AWS Cloud WAN

A managed global network service to build, manage, and monitor a private network that connects VPCs, Transit Gateways, VPNs, SD-WAN, and on-premises sites using a single **core network policy**.

### Architecture links
- <a href="https://docs.aws.amazon.com/network-manager/latest/cloudwan/cloudwan-what-is.html" target="_blank" rel="noopener noreferrer">What is AWS Cloud WAN</a>
- <a href="https://docs.aws.amazon.com/network-manager/latest/cloudwan/cloudwan-core-network-edges.html" target="_blank" rel="noopener noreferrer">Core network edges</a>
- <a href="https://docs.aws.amazon.com/whitepapers/latest/aws-vpc-connectivity-options/aws-cloud-wan.html" target="_blank" rel="noopener noreferrer">AWS Cloud WAN in the VPC connectivity options whitepaper</a>

### Design
- Treat the **core network policy** as code. Store it in version control, review changes, and use the policy's **version history** and rollback.
- Use **segments** for isolation (for example, `production`, `development`, `shared-services`, `inspection`). Keep segment count modest and aligned to security boundaries.
- Use **attachment policies with tags** (for example, `segment=production`) so attachments join the right segment automatically. Control who can tag attachments with IAM and SCPs.
- Choose **Core Network Edges (CNEs)** in the Regions where you have workloads, users, or on-premises connectivity. Choose an **ASN range** that does not overlap with your existing networks, and plan it ahead.
- Use **segment actions** (`share`, `create-route`) to control which segments can communicate. Prefer explicit sharing over broad connectivity.
- Use **network function groups** and **service insertion** to route traffic through inspection VPCs (for example, with Network Firewall) between segments or between Regions, rather than hand-built route tables.
- Enable **edge-to-edge routing** and control it with the policy, not static routes spread across many places.
- Use **routing policy** features (for example, route filtering, summarization, and BGP attribute control, where available) to control route propagation and avoid advertising too many routes.

### Attachments and connectivity
- Attach **VPCs in multiple AZs** (subnets in each AZ) for resilience.
- Enable **appliance mode** on VPC attachments for inspection VPCs.
- Use **Transit Gateway peering (route table attachments)** to integrate existing Transit Gateways during migration.
- Use **Direct Connect gateway** attachments (via a Transit Gateway or directly, where supported) and **Site-to-Site VPN** for hybrid connectivity.
- Use Site-to-Site VPN with **BGP** and **equal-cost multipath** where supported. Use **Connect attachments (GRE/Tunnel-less Connect)** for SD-WAN integrations.
- Avoid overlapping CIDRs between VPCs in the same segment.

### Operations
- Use **Network Manager** for the global topology view, route analyzer, and event monitoring.
- Enable **CloudWatch metrics** and **EventBridge** notifications for policy changes and attachment state changes.
- Use **AWS RAM** to share the core network across accounts in your organization.
- Restrict policy changes with IAM and require approvals. A policy change can alter connectivity for the whole network.
- Use **Network Access Analyzer** and **Reachability Analyzer** to verify intended and unintended paths.

---

## 4. AWS Transit Gateway

A regional network hub that connects VPCs, VPNs, Direct Connect gateways, and other Transit Gateways.

### Architecture links
- <a href="https://docs.aws.amazon.com/vpc/latest/tgw/how-transit-gateways-work.html" target="_blank" rel="noopener noreferrer">How Transit Gateways work</a>
- <a href="https://docs.aws.amazon.com/vpc/latest/tgw/transit-gateway-isolated-shared.html" target="_blank" rel="noopener noreferrer">Isolated VPCs with shared services scenario</a>
- <a href="https://docs.aws.amazon.com/vpc/latest/tgw/transit-gateway-appliance-scenario.html" target="_blank" rel="noopener noreferrer">Centralized appliance (inspection VPC) scenario</a>
- <a href="https://docs.aws.amazon.com/vpc/latest/tgw/tgw-best-design-practices.html" target="_blank" rel="noopener noreferrer">Transit Gateway design best practices</a>

### Design
- **Use one Transit Gateway per Region** for most deployments. Add more only for strong isolation or quota reasons.
- Use a **dedicated, small subnet per AZ per VPC for TGW attachments** (for example, /28) to keep the attachment ENIs separate from workloads, and to allow tight NACLs.
- Attach the VPC in **every AZ where workloads run**. A Transit Gateway keeps traffic in the same AZ only when the VPC has a subnet attached in that AZ.
- Use **separate route tables** for isolation (for example, `prod`, `dev`, `shared`, `on-prem`) and **disable default route table association and propagation** so connectivity is intentional.
- Use **propagation** for dynamic routes and **static routes** for blackholes and overrides.
- **Summarize CIDRs** and plan non-overlapping IP space. Use IPAM (**Amazon VPC IP Address Manager**) to manage allocations.
- For inspection, use a **centralized inspection VPC with appliance mode** enabled to preserve flow symmetry.
- Use **blackhole routes** to explicitly block traffic between environments.
- Use **Transit Gateway peering** for inter-Region connectivity. Peering uses **static routes** only. Consider Cloud WAN if you need dynamic routing across many Regions.
- Use **multiple Site-to-Site VPN tunnels with ECMP** to exceed the per-tunnel throughput limit (approximately 1.25 Gbps per tunnel). Use **Transit Gateway Connect** for SD-WAN.
- Note: ECMP across multiple Direct Connect transit VIFs is also possible. Check current limits and behavior.

### Security
- Apply **least-privilege IAM** to Transit Gateway APIs (route table changes, attachment association).
- Use **SCPs** to prevent unwanted attachments or deletion.
- Share with **AWS RAM** within your organization. Enable **auto-accept** only when your account structure is trusted. Otherwise, require attachment acceptance.
- Use security groups and NACLs in VPCs for host-level control. Transit Gateway itself does not filter traffic. Security group referencing across attached VPCs is available in the same Region where supported.

### Monitoring and operations
- Enable **Transit Gateway Flow Logs** to S3, CloudWatch Logs, or Firehose.
- Monitor CloudWatch metrics: `BytesIn`, `BytesOut`, `PacketDropCountNoRoute`, `PacketDropCountBlackhole`, and per-attachment metrics.
- Use **Transit Gateway Network Manager** for topology and **Route Analyzer** to verify paths.
- Know the **quotas** (for example, attachments, routes per route table, bandwidth per VPC attachment per AZ) and request increases before you hit them.
- Manage everything with IaC and keep a documented route table and CIDR plan.
- Use **tags** on attachments for cost allocation. Data processing charges apply per GB, so account for them in the design.

---

## 5. AWS Direct Connect

A dedicated private network connection from your premises to AWS.

### Architecture links
- <a href="https://docs.aws.amazon.com/directconnect/latest/UserGuide/Welcome.html" target="_blank" rel="noopener noreferrer">What is AWS Direct Connect</a>
- <a href="https://aws.amazon.com/directconnect/resiliency-recommendation/" target="_blank" rel="noopener noreferrer">Direct Connect resiliency recommendations</a>
- <a href="https://docs.aws.amazon.com/directconnect/latest/UserGuide/resiliency_toolkit.html" target="_blank" rel="noopener noreferrer">Resiliency toolkit and failover testing</a>
- <a href="https://docs.aws.amazon.com/whitepapers/latest/aws-vpc-connectivity-options/aws-direct-connect.html" target="_blank" rel="noopener noreferrer">Direct Connect in the VPC connectivity options whitepaper</a>
- <a href="https://docs.aws.amazon.com/whitepapers/latest/aws-vpc-connectivity-options/aws-direct-connect-aws-transit-gateway.html" target="_blank" rel="noopener noreferrer">Direct Connect with Transit Gateway</a>

### Resiliency
- Follow AWS Direct Connect **resiliency recommendations**:
  - **Maximum resiliency**: separate connections terminating on **separate devices in more than one Direct Connect location** (at least two locations, two devices each) for critical workloads.
  - **High resiliency**: one connection at each of at least two locations.
  - Development and test workloads can use lower tiers.
- Use **different on-premises routers and different carriers or paths** for diverse connections.
- Use a **Site-to-Site VPN as backup** over the internet (or over Direct Connect public/transit VIF where applicable) with BGP, with correct **AS path / local preference** so Direct Connect is preferred.
- Use **Link Aggregation Groups (LAG)** for more bandwidth at one location. LAG is not a replacement for location diversity.
- Test failover regularly using the **Direct Connect Resiliency Toolkit failover testing** feature.

### Virtual interfaces and gateways
- Use a **Direct Connect gateway** with a **Transit Gateway association** (transit VIF) for multi-VPC, multi-Region access, or a **private VIF** to a Virtual Private Gateway for simple cases.
- Use **public VIFs** only to reach AWS public endpoints. Use a **private VIF with VPC endpoints** for private access to AWS services where possible.
- Use **separate VIFs per environment or trust zone** when you need traffic and routing separation.
- Use **jumbo frames (MTU 9001)** on private and transit VIFs where supported end-to-end. Transit VIFs support an MTU of 8500.
- Advertise only the **prefixes you need**. Respect the per-VIF advertised route limits (private VIF and transit VIF limits differ, so check the quotas), and **summarize** routes.
- Use **BGP MD5 authentication** and keep BGP keys in a secure store.
- Configure **BFD** (Bidirectional Forwarding Detection) for fast failure detection. Direct Connect enables BFD on the AWS side, and you must configure it on your router.
- Use **BGP communities** (local preference, AS path prepending) to engineer traffic.

### Security
- Use **MACsec** (10 Gbps and 100 Gbps dedicated connections, on supported locations) for Layer 2 encryption. Use **IPsec VPN over Direct Connect** (Site-to-Site VPN over a public or transit VIF, with private IP VPN) for Layer 3 encryption where required.
- Restrict who can create connections and VIFs with IAM, and use **tags**.

### Capacity and cost
- Choose **dedicated connections** (1, 10, 100 Gbps) for sustained high throughput. Use **hosted connections** from partners for smaller or faster-to-provision needs.
- Plan for **lead time**: cross connects and carrier circuits can take weeks.
- Use **Direct Connect SiteLink** to connect your sites to each other over the AWS backbone, where it makes sense.
- Be aware of **data transfer out** pricing, which is lower than internet pricing, and port-hour charges.

### Monitoring
- Monitor CloudWatch metrics: `ConnectionState`, `ConnectionBpsEgress/Ingress`, `ConnectionLightLevelTx/Rx`, `ConnectionErrorCount`, and VIF metrics.
- Alarm on **connection down**, **light-level degradation**, and **BGP session** state changes.
- Subscribe to **AWS Health** events for maintenance notifications.
- Use **Network Synthetic Monitor** or **CloudWatch Internet Monitor** and Network Manager for end-to-end visibility.

---

## How the services fit together

| Need | Typical service |
| --- | --- |
| Regional hub-and-spoke VPC connectivity | Transit Gateway |
| Global, policy-driven network across Regions and sites | Cloud WAN |
| Private, consistent on-premises connectivity | Direct Connect (with VPN backup) |
| Stateful traffic inspection and IPS | Network Firewall (in an inspection VPC) |
| DNS-layer threat blocking and exfiltration control | Route 53 Resolver DNS Firewall |

Reference pattern:

```
On-premises ── Direct Connect (2 locations) + VPN backup
                      │
              Direct Connect gateway
                      │
        Transit Gateway / Cloud WAN core network
         ├── Segment: prod        (VPCs)
         ├── Segment: dev         (VPCs)
         ├── Segment: shared      (DNS, endpoints)
         └── Inspection VPC       (Network Firewall, appliance mode)
                      │
     Every VPC: Route 53 Resolver DNS Firewall rule groups
```

### Cross-cutting recommendations
- **IaC and CI/CD** for every resource, with peer review.
- **Multi-account** structure with a dedicated network account. Share with AWS RAM.
- **Central logging** to a log archive account. Enable flow logs, firewall logs, and DNS query logs.
- **IP address planning** with IPAM and non-overlapping CIDRs from the start.
- **Least privilege** IAM and SCP guardrails on network changes.
- **Test failover and rule changes** before production, and document runbooks.
- **Cost awareness**: data processing on Transit Gateway, Network Firewall, and cross-AZ or cross-Region traffic.

---

## References

- <a href="https://docs.aws.amazon.com/network-firewall/latest/developerguide/" target="_blank" rel="noopener noreferrer">AWS Network Firewall Developer Guide</a>
- <a href="https://aws.github.io/aws-security-services-best-practices/guides/network-firewall/" target="_blank" rel="noopener noreferrer">AWS Security Services Best Practices: Network Firewall guide</a>
- <a href="https://aws.github.io/aws-security-services-best-practices/guides/network-firewall/quick-reference/docs/" target="_blank" rel="noopener noreferrer">Network Firewall best practices quick reference</a>
- <a href="https://aws.github.io/aws-security-services-best-practices/guides/firewall-overview/fundamentals/docs/" target="_blank" rel="noopener noreferrer">AWS Security Services Best Practices: Firewall overview (fundamentals)</a>
- <a href="https://aws.github.io/aws-security-services-best-practices/guides/dns-firewall/" target="_blank" rel="noopener noreferrer">AWS Security Services Best Practices: DNS Firewall guide</a>
- <a href="https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver-dns-firewall.html" target="_blank" rel="noopener noreferrer">Route 53 Resolver DNS Firewall</a>
- <a href="https://docs.aws.amazon.com/network-manager/latest/cloudwan/" target="_blank" rel="noopener noreferrer">AWS Cloud WAN User Guide</a>
- <a href="https://docs.aws.amazon.com/vpc/latest/tgw/" target="_blank" rel="noopener noreferrer">AWS Transit Gateway User Guide</a>
- <a href="https://docs.aws.amazon.com/vpc/latest/tgw/tgw-best-design-practices.html" target="_blank" rel="noopener noreferrer">Transit Gateway design best practices</a>
- <a href="https://docs.aws.amazon.com/directconnect/latest/UserGuide/" target="_blank" rel="noopener noreferrer">AWS Direct Connect User Guide</a>
- <a href="https://aws.amazon.com/directconnect/resiliency-recommendation/" target="_blank" rel="noopener noreferrer">Direct Connect resiliency recommendations</a>
- <a href="https://docs.aws.amazon.com/network-firewall/latest/developerguide/architectures.html" target="_blank" rel="noopener noreferrer">Network Firewall architectures</a>
- <a href="https://docs.aws.amazon.com/whitepapers/latest/building-scalable-secure-multi-vpc-network-infrastructure/welcome.html" target="_blank" rel="noopener noreferrer">AWS Whitepaper: Building a Scalable and Secure Multi-VPC AWS Network Infrastructure</a>
- <a href="https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html" target="_blank" rel="noopener noreferrer">AWS Well-Architected Framework: Reliability and Security pillars</a>
