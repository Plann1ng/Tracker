# Network Troubleshooting & Operational Changes

This repository contains a curated list of real-world networking, security, and infrastructure issues I have worked on, documented in a **Problem / Solution** format.
**NOTE**: All operations mentioned below have been documented with RCA and Solution and preversed following the company's policy as future guide and reference.

> **Professional References:** Selected customer feedback and
> satisfaction ratings from my time as a Technical Consulting
> Engineer at Cisco TAC are available in the
> [Customer Feedback & Professional Recognition](#customer-feedback--professional-recognition)
> section at the end of this portfolio.

---

## VPN Certificate Prompt During Windows 11 OOBE

**Problem:**
During Windows 11 OOBE enrollment via Intune, Cisco Secure Client was preinstalled but on first VPN connection users were prompted to manually select a certificate. The VPN client was using a test profile instead of the intended custom XML profile, any profile changes on the XDR side appeared to have no effect on newly enrolled devices.

**Solution:**
The issue was caused by a static XDR deployment package being converted to a .intune file and reused in Intune. Changes to the XDR deployment were not applied until the package was rebuilt, reconverted, and replaced on Intune.

---

## Domain Contoller migration causing VPN connection outage.

**Problem**

The corporation laptops lost all **VPN** connection during a migration from AD to Intune. It was planned that the new Windows 11's will be using the Entra as an AD and old Windows 10's on-prem AD. This change caused unexpected results due to the poor planning and trusting the Consultants too much.

**Solution**

Firstly the connection was restored by migrating all the users from AD authorization to Umbrella based cloud authentication, that has prevented the outage and gave us enough time to troubleshoot for the RCA without any pressure while keeping up the availability. After some jogging between the lines of logs, configurations, Intune, Entra, ISE, FMC, On-prem AD the issue was finally identified. It was a missing ISE authorization rule that was not matching the new Machines managed by Entra due to the fact that the current Authorization Rules were configured to match on-prem Attributes.


## Cisco Secure Mail – CLI Access

**Problem:**
Administrative troubleshooting and automation were limited due to missing CLI access on the cloud-based Cisco Secure Mail environment.

**Solution:**
Enabled and validated CLI access on the cloud-based Cisco Secure Mail instance to allow advanced troubleshooting and administrative operations in cooperation with Cisco TAC using PKI components.

---

## Catalyst Center Not Joining Network

**Problem:**
A newly deployed Catalyst Center appliance could not join the network. Routing, ARP, firewall rules, packet captures, MAC learning, re-imaging, and version upgrades did not resolve the issue.

**Solution:**
After exhausting all software and network troubleshooting steps, the appliance was replaced via RMA. The issue was confirmed to be a hardware failure despite the device being brand new.

---

## VLAN Migration Automation for Dell Devices

**Problem:**
During network segmentation, only switch ports connected to Dell laptops needed to be migrated from VLAN 3 to VLAN 3010, including cases where devices were not connected at execution time.

**Solution:**
Developed automation that logs into switches, checks MAC address tables, validates vendor, VLAN, and port mode, then changes the VLAN and logs the previous configuration. A second workflow listens for syslog interface-up traps to handle devices connecting after execution.

**NOTE**:Code can be found at [Network Automation Scripts](https://github.com/Plann1ng/Dynamic-VLAN-Automation/blob/main/README.md)


---

## Site-to-Site VPN Modification

**Problem:**
A municipality site-to-site VPN required modification to support an additional jump host.

**Solution:**
Corrected and extended the site-to-site tunnel configuration to support the new jump host while maintaining existing connectivity.

---

## PDART Report for Catalyst Center Integration

**Problem:**
Catalyst Center integration required a PDART report generated from Prime.

**Solution:**
Generated and validated the PDART report from Prime to complete Catalyst Center integration requirements.

---

## Wi-Fi Drops After Controller Migration

**Problem:**
After migrating from Aire-OS to a 9800 controller, Wi-Fi clients experienced random disconnections.

**Solution:**
Identified a VLAN name mismatch between ISE authorization rules and the controller. Aire-OS tolerated the mismatch, while the 9800 enforced strict validation. Corrected the ISE configuration.

---

## FMC Automation for Microsoft IP Ranges

**Problem:**
Firewall access rules relying on Microsoft IP ranges required frequent manual updates.

**Solution:**
Created a dedicated AD service account and a PowerShell automation that retrieves Microsoft IP ranges weekly and updates FMC access lists automatically.

---

## Firewall Policy Cleanup

**Problem:**
Firewall access control policies contained redundant and outdated rules.

**Solution:**
Cleaned up and optimized firewall access control policies while implementing necessary rule updates.

---

## Daily XDR / Secure Mail Operations

**Problem:**
Ongoing security operations required continuous monitoring and incident handling.

**Solution:**
Performed daily monitoring of XDR, EDR, and Secure Mail, investigated incidents, and handled false positives and suspicious activity.

---

## VPN Profile Automation and Hardening

**Problem:**
VPN users had to manually launch Secure Endpoint and connect when moving to unsecured networks, with limited OS coverage.

**Solution:**
Automated VPN behavior and enforced stricter profile rules across multiple operating systems, eliminating manual user interaction which was causing wider attack surface for the organization due to human errors, or simply forgetting to connect to VPN.

---

## Microsoft Teams VPN Call Drops

**Problem:**
Direct Teams calls dropped after approximately 10 seconds when one user was on VPN and the other was on-site.

**Solution:**
After packet captures and protocol analysis, identified non–VPN-friendly direct call behavior. Implemented VPN split tunneling for required traffic, resolving the issue.

---

## Umbrella Site and Application Cleanup

**Problem:**
Umbrella policies included unnecessary applications and incomplete site coverage.

**Solution:**
Added all network sites to Umbrella and excluded unnecessary applications based on user roles.

---

## Secure Endpoint Service Control for Technicians

**Problem:**
System technicians could not stop Secure Endpoint services for maintenance, and documentation alone posed a security risk.

**Solution:**
Provided a controlled automation script allowing service control only for users with the required permissions, aligned with zero-trust principles.

---

## Guest Wi-Fi Internet Access Issue

**Problem:**
Guest users had no internet access on first connection even after accepting terms of service.

**Solution:**
Identified inconsistent configuration between the ISE and WLC and missing NAC State and Av-pair reauthentication enforced on both sides causing an authentication preventing VLAN enforcement. Adjusting the configuration resolved the issue without requiring reconnects.

---

## AD to Entra Authorization Integration

**Problem:**
Network authorization rules required migration from on-prem Active Directory to Entra-based identity.

**Solution:**
Assisted with architecture and integration, implementing certificate injection during OOBE and ISE validation with cached-certificate fallback for resilience.

Flow diagram can be seen below:

![Auth Flow](Auth-Logic.png)


---

## Windows 11 Upgrade Timeouts

**Problem:**
Windows 11 upgrades failed due to timeouts caused by intensive EDR file inspections.

**Solution:**
Created a separate EDR policy for upgrade scenarios and excluded required upgrade processes, resolving timeouts.

---

## Management VLAN Segmentation

**Problem:**
Switch management traffic was using client VLANs.

**Solution:**
Created a dedicated management VLAN and migrated all switch management interfaces to it.

---

## Access Point Replacement

**Problem:**
A large number of access points required replacement and reconfiguration.

**Solution:**
Replaced over 200 access points and corrected their configurations post-deployment.

---

## Firewall Patching

**Problem:**
Firewall software required security patching.

**Solution:**
Patched firewall systems in accordance with maintenance procedures.

---

## Physical Switch Replacement

**Problem:**
Legacy switches required hardware replacement with configuration preservation.

**Solution:**
Replaced physical switches and migrated configurations successfully.

---

## PKI Certificate Expiry

**Problem:**
Expired PKI components affected multiple network and security platforms.

**Solution:**
Replaced expired PKI certificates across WLC, ISE, FMC, Prime, and Catalyst Center.

---

## Guest Network Outage During ISE Certificate Replacement

**Problem:**
During a guest certificate replacement on Cisco ISE, external consultants replaced the certificate without awareness of a known Cisco bug that requires an ISE service restart. Because an ISE restart was not possible during production hours, AAA Override and NAC state were disabled on only one of the two independent WLCs (Catalyst 9800). The second WLC (AireOS) continued enforcing AUP/NAC, causing guest authentication failures and a large number of urgent service requests.

**Solution:**
The issue was quickly identified as an inconsistent workaround across the two independent WLCs. Disabling AAA Override and NAC state on the AireOS WLC as well immediately restored guest network connectivity. This bypassed the AUP and guest certificate dependency until a proper ISE restart could be scheduled outside production hours.

**Bug:**
https://bst.cloudapps.cisco.com/bugsearch/bug/CSCwc64480


---

## Automatic SSL Key Renew Automation

**Problem:**
SSL Cert expiry is currently painful for our environment, there are many of them that needs to be changed and keeping them in mind or relying on logs is no reliable. Human errors happen which causes service interruptions, double work, unnecesary stress, consuming time from the employees as well, therefore I am automating this. 

Flow diagram cn be seen below:

![Cert Cycle](Cert-Cycle.png)

**Solution:**
The solution works with protocol ACME and some custom scripts that are inh help for reading files, shell script to be added for the ISE, FPR, WLC. (Currently in progress, to be updated.)

NOTE: The code for this is currently private as is planned to be B2B software under development

---

## NetBox-Based DDI Automation Platform

**Problem:**
The environment lacked a centralized and authoritative DDI (DNS, DHCP, IPAM) control layer. DNS records, DHCP scopes, VLAN data, and infrastructure inventory were fragmented across Windows DNS, DHCP, and Catalyst Center, resulting in limited visibility, no automated correlation between datasets, and manual documentation updates whenever new VLANs or servers were introduced.

**Solution:**
A custom NetBox-based DDI automation platform that consolidates DNS, DHCP, VLAN, and infrastructure data via API-driven Python integration with NetBox Community and Catalyst Center. DHCP scopes are synchronized as prefixes with state, ranges, failover details, and utilization metrics. Static DNS A records are imported with health validation, duplicate detection, and classification, including controlled promotion of orphaned records to managed “Server & Service” objects while excluding DHCP-managed prefixes.

Infrastructure devices are synchronized from Catalyst Center with serial numbers, models, management IPs, and interface inventories. Missing device types are created dynamically, interface templates are generated from discovered hardware, and primary management IPs are assigned with duplicate protection.

Dynamic DHCP leases are excluded to maintain NetBox as a source of truth rather than an endpoint inventory system. Planned enhancements include reverse DNS validation, DHCP reservation synchronization, drift detection, structured audit logging, and MAC-to-switch-port correlation.

Provides the ability to keep the network documentation relevant without any extra work, eleminating human error and preserving information always up-to-date.

---

## Corporational License Agent
**Problem:**
The corporation does have multiple different licenses for many kind of solutions and it is hard to try to keep up with all those different licenses that have seperate URLs and seperate workflow. Additonally even in case someone does learn how to go through all the unique licensing portals it is bound to be forgotten as it is rarely being interacted with. This creates a pain point where one needs to re-check how to work within the multiple licensing solutions of different vendors which consumes time, as well as no central hub to get the most relevant information about all the licenses within the organization at once. These licenses are crucial part of the organizational workflow on the day-to-day life as multiple systems rely on these licenses to function and keep both security and connectivity intact.

**Solution:**
A custom AI agent that was trained to handle all the vendors the organization have agreement with, their documentation on how to handle unique cases (for example how to transfer license from one smart account to another) and organizational data ingested (for example inventory, purchases, license consumptions, tokens etc.) made as a single hub where all questions about all different licenses can be answered for no time without requiring the users to go through a painful guideline over and over again.

---

## VPN connections randomly establishing on trusted network
**Problem:**
VPN connections are being re-established in corporational network after working from a remote workplace, this issue is not persistance and seems to have a random pattern, however it maybe be troublesome for the end-users who are not fluent with VPN solution's workflow as when the VPN connects on trusted network there is path mismatch and the end user can not access resoures that they should be able to in theory.

**Solution:**
After digging further onto the VPN profile that is currently used one thing makes impression, the TrustedNetworkPolicy for the VPN profile is at "Pause" which means if the users allocate from an untrusted network towards trusted the VPN connection will be paused and upon leaving it will resume the session, however the client sometimes does not recognize the office quickly or consistently enough as trusted, and because Pause keeps the old VPN session around, that can leave the laptop in a half-wrong network state which triggers Auto-Reconnect within trusted network, The solution is simply to end the current session with "Disconnect" option upon entering trusted network which clears the session and prevents mismatches or half-states

## IDP disfucntions after firewall update
**Problem:**
After upgrading corporational firewalls to a newer patch due to certain bugs the organizational IDP stops passing traffic even though no ACL changes were ever changed for this particular flow. As temporary solution FastPath was implemented,however RCA is neccesarry. The IDP uses VXLAN connections on top of regular datapath. This is critical for the current corporation as access to all organization specific services are being verified over this solution. If this does not work the organization have no visible face or everyday services on the public and/or the private network.

**Solution:**
Packet captures show that usual communcation goes through as expected, however specific docker VXLAN traffic is being dropped due to new snort features after the update even though it is not mentioned in the Release Notes. Allowing this traffic with ACL have resolved the issue and FastPath is no longer needed. 


*Reference to the bug:*
"Symptom:
Document about Multi-layer traffic inspection  states that "Multi-layer inspection for Security Intelligence—Snort 3 detects the innermost IP address regardless of the layer." However, it is not explicitly mentioned that the  innermost header will only be inspected by snort3 if L7 Rule is configured.

Conditions:
Include L7 rule condition as well which triggers snort3 deep inspection intelligence for multi-layer traffic

Workaround:
n/a

Further Problem Description:
Reference Link: https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/snort/740/snort3-configuration-guide-v74.pdf

If using L7 condition(url filtering, app-id, geolocation etc) in the rule or a security intelligence feature in the ACP, we need an ACP rule with inner header for rules to match. With dns sinkhole, which is part of DNS policy in SI, both inner and outer header is required in an ACP for rules to match."

P.S: The bug is not publicly visible.



## SEFOS / Jitsi On-Prem High Availability Infrastructure Migration

**Problem:**  
The existing on-premise SEFOS/Jitsi environment needed to be rebuilt and migrated to a new infrastructure with proper redundancy, network segmentation and centralized management. The new design required three Docker Swarm managers, three worker nodes, a dedicated Ansible server, redundant load balancers, monitoring, TURN services and integration with the existing Cisco Secure Firewall environment.

The migration also had to preserve the existing public Jitsi service address while providing HTTPS, WebRTC media on UDP 10000-10002, monitoring access and automatic failover without interrupting users.

**Solution:**  
Built the new environment from the network layer upward, including a dedicated DMZ, routing, firewall ACLs, outbound PAT, DNS and management access. Deployed and validated a three-manager / three-worker Docker Swarm running Jitsi Web, Jicofo, Prosody, Jitsi Videobridge, Coturn, HAProxy, Grafana, Prometheus and VictoriaMetrics. A dedicated Ansible server was also configured with SSH key-based access to all Swarm nodes.

Implemented two SKUDONET Community Edition load balancers in active/passive HA. The public service VIP is shared between both load balancers, HTTPS is distributed toward the Jitsi workers, and WebRTC media is deterministically forwarded as UDP 10000, 10001 and 10002 toward the respective Jitsi Videobridge nodes. HTTP was configured to redirect cleanly to HTTPS.

During failover testing, the service VIP successfully moved between load balancers but connectivity initially failed because the upstream firewall retained the previous node's ARP entry. The issue was identified through packet captures, ARP inspection and failover testing, and resolved by adding automatic gratuitous ARP announcements during cluster promotion. After the change, the firewall automatically learns the new load-balancer MAC and both HTTPS and UDP media continue through a node failure.

The final environment was validated with full load-balancer failover, Docker Swarm health checks, DNS/TLS validation, packet captures for all media ports, monitoring access, Ansible connectivity and management access through the organization's jump server. Temporary migration firewall rules were removed after successful cutover.

**Technologies:** Cisco FTD/FMC, SKUDONET, Docker Swarm, Jitsi, Jitsi Videobridge, HAProxy, Coturn, Ansible, Grafana, Prometheus, VictoriaMetrics, VMware, Linux, DNS, TLS, WebRTC.


## VMware vCenter Authentication Failure Caused by Expired Certificates

**Problem:**

The vSphere Client stopped allowing users to log in, returning an error while fetching identity providers. The management interface remained reachable and most VMware services appeared healthy, but internal SSO authentication was failing.

**Solution:**

Investigated DNS resolution, service health, proxy logs, SSO logs and the certificates stored in VECS. Identified five expired Solution User certificates that prevented VMware services from authenticating against SSO. The logs confirmed the failure with repeated “Solution user cert is not valid” errors.

Verified recovery options, created a recovery snapshot and used Broadcom’s official vCert utility to replace all six Solution User certificates with VMCA-signed certificates. The process updated the certificate stores, service-principal registrations and associated vCenter extension thumbprints.

Restarted VMware management services and confirmed that normal vSphere Client login worked again. Follow-up checks showed all six active Solution User certificates as valid, with matching registrations and extension thumbprints. No reboot of the vCenter appliance or ESXi hosts was required.

Documented the root cause, repair procedure and remaining certificate-health findings for separate follow-up.

**Technologies:** VMware vSphere, vCenter, ESXi, SSO, VECS, VMCA, vCert, PKI, Linux.


## Visitor Management System — Architecture and Backend Development

**Problem:**

A new visitor-management solution required a backend capable of identifying employees, checking their availability, routing visitors to the appropriate department and managing check-in, badges and checkout. The workflows needed to connect organizational information, calendar availability, Teams presence and IT ServiceDesk routing.

**Solution:**

Designed the technical architecture and developed a PowerShell backend proof of concept. Implemented organizational and employee lookup through Microsoft Entra ID, identity resolution and availability checks combining Exchange/EWS calendar information with repeated Teams-presence checks through Microsoft Graph.

Developed workflows for reception check-in, visits to known employees, IT ServiceDesk routing, active-visit tracking, badge management and QR-based checkout. Added backend status checks, stale-visit maintenance and notification testing.

Prepared a documented handoff for GUI integration, including the architecture, workflow descriptions, backend interface contract, script-to-button mapping and known integration gaps. This established how the frontend should call the backend functions and handle their results.

The backend was developed as a functional proof of concept. GUI integration, shared database storage, production authentication, retention requirements and reliable end-to-end notification delivery remain part of the production-readiness work.

**Technologies:** PowerShell, Microsoft Entra ID, Microsoft Graph, Exchange/EWS, Microsoft Teams, ServiceDesk integration, QR codes.


## Windows Server 2025 – Duplicate Machine SID Remediation

**Problem:**

Three production Windows Server 2025 servers hosting critical LifeCare services experienced RDP authentication failures despite having functional network connectivity and open RDP ports.

Investigation of Windows Security and LSA event logs revealed NTLM authentication failures caused by identical machine SIDs across the three servers, most likely originating from improper VM cloning. Recent Microsoft security hardening exposed this previously undetected issue.

Rebuilding the servers would have required significant application reconfiguration, downtime and coordination with external application providers.

**Solution:**

Designed an isolated VMware testing environment using full clones of production servers and a dedicated virtual switch without physical uplinks. Reproduced the authentication failure and evaluated SIDCHG as an alternative to rebuilding the affected servers.

Developed a PowerShell-based pre- and post-change auditing procedure covering Windows services, local identities, NTFS permissions, scheduled tasks, certificates, IIS configuration and DPAPI encryption. Successfully validated the SID change and restored RDP authentication within the isolated environment without identifying harmful regressions within the tested scope.

Following successful laboratory validation, coordinated a production maintenance window, verified Veeam backups, created VMware recovery snapshots and gracefully stopped LifeCare and IIS services.

Successfully regenerated unique machine SIDs across all three production servers while preserving existing Active Directory secure channels, application configurations and service availability. Post-change checks confirmed successful Windows restarts and operational application services.

The remediation eliminated the duplicate machine SIDs without requiring operating system reinstallation or application redeployment. Temporary laboratory infrastructure and maintenance snapshots were subsequently cleaned up.

**Technologies:** Windows Server 2025, VMware vSphere, ESXi, SIDCHG, Active Directory, PowerShell, NTLM, RDP, LSA, IIS, DPAPI, PKI, Veeam Backup & Replication.


## Enterprise Hybrid Cloud Disaster Recovery – Azure & Veeam

**Problem:**

The organization required a comprehensive disaster recovery solution capable of restoring critical infrastructure and business services in the event of a complete on-premises infrastructure failure, ransomware attack or physical data center disaster.

While existing backup infrastructure provided protection against individual server failures and data loss, a geographically independent recovery environment was required to ensure business continuity during a larger infrastructure disaster.

**Solution:**

Designed and implemented a hybrid cloud disaster recovery architecture integrating the existing VMware vSphere infrastructure with Veeam Backup & Replication, immutable backup storage, Veeam Data Cloud Vault and Microsoft Azure.

The architecture incorporates:

- Geographically independent and immutable off-site backup storage.
- A warm disaster recovery environment in Microsoft Azure.
- Infrastructure dependency mapping and prioritized recovery groups.
- Recovery sequencing for Active Directory, DNS, databases, file servers and business-critical applications.
- Network segmentation, routing and security considerations for the secondary environment.
- Defined Recovery Time Objectives (RTO) and Recovery Point Objectives (RPO).
- Documented disaster recovery procedures and controlled service restoration workflows.
- Cloud cost optimization without maintaining an unnecessarily expensive, fully operational secondary data center.

The solution provides the organization with a structured recovery capability independent of the primary physical infrastructure, improving organizational resilience against ransomware, infrastructure failure and major disasters while maintaining control over operational costs.

**Technologies:** Microsoft Azure, VMware vSphere, Veeam Backup & Replication, Veeam Data Cloud Vault, Immutable Storage, Active Directory, Network Security, Disaster Recovery Architecture and Business Continuity Planning.

**Figure:** High-level hybrid disaster recovery architecture combining on-prem VMware, Veeam, immutable storage, Veeam Data Cloud Vault and Microsoft Azure warm DR.

```mermaid
flowchart LR
    U[IT Operations / DR Runbook] --> VBR[Veeam Backup & Replication]

    subgraph PROD[Primary Production Environment - On-Prem VMware vSphere]
        VC[vCenter / ESXi Cluster]

        subgraph CRIT[Priority Recovery Group 1 - Core Infrastructure]
            AD[Active Directory / DNS]
            DB[SQL / Core Databases]
        end

        subgraph APPS[Priority Recovery Group 2 - Business Services]
            FILES[File Servers]
            MAIL[Mail / Collaboration]
            APPSRV[Application Servers]
            MGMT[Management / Monitoring / Security Systems]
        end

        VC --> AD
        VC --> DB
        VC --> FILES
        VC --> MAIL
        VC --> APPSRV
        VC --> MGMT
    end

    VC --> VBR

    subgraph BACKUP[Backup & Protection Layer]
        IMM[Immutable Backup Repository]
        VDC[Veeam Data Cloud Vault]
    end

    VBR --> IMM
    VBR --> VDC

    subgraph AZ[Microsoft Azure - Sweden Region Warm DR]
        VNET[Azure Virtual Network / Segmentation]

        subgraph COREAZ[Recovered Core Services]
            AZAD[Recovered AD / DNS]
            AZDB[Recovered Databases]
        end

        subgraph APPAZ[Recovered Business Services]
            AZFILE[Recovered File Servers]
            AZMAIL[Recovered Mail / Collaboration]
            AZAPP[Recovered Application Servers]
            AZMGMT[Recovered Management / Security Systems]
        end

        VNET --> AZAD
        VNET --> AZDB
        VNET --> AZFILE
        VNET --> AZMAIL
        VNET --> AZAPP
        VNET --> AZMGMT
    end

    IMM -. Recovery Source .-> VBR
    VDC -. Secondary Recovery Source .-> VBR
    VBR -->|Restore / Replica / Recovery Orchestration| AZ

    subgraph DRFLOW[Recovery Logic]
        RPO[RPO Target: ~4 hours]
        RTO[RTO Target: ~2-12 hours for critical services]
        ORDER[Recovery Order:
        1. AD / DNS
        2. Databases
        3. File / Mail / Applications
        4. Remaining services]
        MANUAL[Manual DR Runbook / Controlled Failover]
    end

    U --> MANUAL
    MANUAL --> ORDER
    MANUAL --> RPO
    MANUAL --> RTO
```

## Customer Feedback & Professional Recognition

The following document contains selected direct customer
feedback received during my consulting career at Cisco.

📄 [Customer Feedbacks — Cisco TAC](./Customer_Feedbacks.pdf)
