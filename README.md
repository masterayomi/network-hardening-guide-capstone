# Network Hardening Guide

## 3MTT Cybersecurity Capstone Project

A practical network hardening and security assessment project that transforms a virtualized network from a default configuration into a defense-in-depth security architecture.

**Author:** Adetugbo Taiwo  
**Track:** Cybersecurity  
**Programme:** 3MTT Next Gen Cohort  
**Brief ID:** CS041  
**Project Date:** July 2026

## Project Overview

This project demonstrates the practical hardening of a small virtualized network using pfSense and Ubuntu. The work follows five major phases:

1. Perimeter hardening
2. Ubuntu host hardening
3. VLAN-based network segmentation
4. IDS/IPS, DNS threat filtering and VPN deployment
5. Security validation and assessment

The objective was to reduce the attack surface, enforce least-privilege network access, strengthen the Ubuntu host, improve monitoring and detection, and validate the resulting security posture.

## Project Objectives

The project aimed to:

- Restrict unnecessary external exposure.
- Apply default-deny firewall principles with explicit allow rules.
- Harden pfSense administrative access.
- Harden Ubuntu authentication and network services.
- Implement VLAN-based segmentation.
- Deploy Suricata for network intrusion detection/prevention.
- Deploy pfBlockerNG for DNS and IP threat filtering.
- Configure WireGuard for secure remote administration.
- Perform security testing with Nmap, Nikto, testssl.sh and Nuclei.
- Audit the Ubuntu host with Lynis.
- Document findings, limitations, remediation and recommendations.

## Laboratory Environment

| Component | Role |
|---|---|
| Oracle VirtualBox | Virtualization platform |
| pfSense | Firewall, router and security gateway |
| Ubuntu | Hardened endpoint/server |
| Test VM | Security testing and validation |
| Nmap | Network reconnaissance and port scanning |
| Nikto | Web server assessment |
| testssl.sh | TLS/SSL assessment |
| Nuclei | Lightweight template-based vulnerability scanning |
| Lynis | Linux security auditing |
| Suricata | IDS/IPS |
| pfBlockerNG | DNSBL and GeoIP threat filtering |
| WireGuard | Secure VPN remote administration |
| Wireshark | Packet capture and analysis |
| fail2ban | Authentication abuse protection |
| AIDE | File integrity monitoring |

## Network Architecture

The hardened design places pfSense at the network perimeter and uses VLAN segmentation to separate management, workloads and guest traffic.

```text
                         INTERNET
                            |
                            |
                    +---------------+
                    |    pfSense    |
                    | Hardened GW   |
                    +---------------+
                       |     |     |
                    VLAN10 VLAN20 VLAN30
                     MGMT   WORK   GUEST
                       |     |      |
                    Ubuntu  Test   Untrusted
                     Admin   VMs    Devices
```

### VLAN Design

| VLAN | Name | Subnet | Purpose |
|---:|---|---|---|
| 10 | MGMT | 192.168.10.0/24 | Management |
| 20 | WORK | 192.168.20.0/24 | Workloads |
| 30 | GUEST | 192.168.30.0/24 | Guest/untrusted traffic |

Inter-VLAN firewall rules were designed to restrict unnecessary communication between segments.

## Security Controls Implemented

### pfSense Perimeter Hardening

The pfSense gateway was hardened by:

- Changing the default administrator password.
- Enforcing HTTPS for WebGUI administration.
- Restricting WebGUI administration to trusted internal access.
- Verifying the LAN anti-lockout rule.
- Blocking private and bogon networks on the WAN.
- Removing the default allow-all LAN rule.
- Implementing explicit allow rules and default-deny behavior.
- Enabling firewall logging.

### Ubuntu Host Hardening

Ubuntu was hardened through:

- Full system updates.
- Automatic security updates.
- UFW with restrictive inbound policy.
- SSH key-based authentication.
- Disabling root SSH login.
- Disabling password-based SSH authentication.
- Restricting SSH users.
- Removing or disabling unnecessary services.
- Kernel security parameter hardening.
- Auditd installation.
- Lynis security auditing.

### VLAN Segmentation

Three VLANs were configured:

- VLAN 10 for management.
- VLAN 20 for workloads.
- VLAN 30 for guest/untrusted traffic.

Firewall rules were used to control inter-VLAN communication and limit access to sensitive network segments.

### Suricata IDS/IPS

Suricata was deployed on pfSense for network monitoring and intrusion detection/prevention.

The project included configuration of WAN and LAN inspection, ET Open rules and scan-related detection categories. A tuning period was included before enabling blocking behavior.

### pfBlockerNG

pfBlockerNG was configured for:

- DNSBL filtering.
- Threat intelligence feeds.
- Malware and privacy-related domain blocking.
- GeoIP-based filtering.

### WireGuard

WireGuard was configured as the secure remote administration VPN.

The documented tunnel uses:

- UDP port 51820.
- A dedicated administration tunnel.
- A VPN address space of `10.200.200.0/24`.
- Public-key authentication.
- A dedicated administration peer.

**Security note:** private keys and pre-shared secrets are intentionally excluded from this repository.

### Security Assessment Tools

The project used multiple complementary assessment tools:

- **Nmap** for network discovery, port scanning and service detection.
- **Nikto** for web server assessment.
- **testssl.sh** for TLS/SSL configuration assessment.
- **Nuclei** for lightweight template-based vulnerability scanning.
- **Lynis** for Ubuntu security auditing.

Nuclei was selected as a lightweight alternative after the planned OpenVAS/Greenbone deployment proved unsuitable for the available laboratory resources.

## Validation and Testing

Validation activities included:

- External TCP and UDP port scanning.
- Service and version detection.
- WebGUI security assessment.
- TLS/SSL assessment.
- Nuclei scanning against the laboratory targets.
- Nmap-generated test traffic for Suricata.
- DNSBL testing.
- GeoIP blocking validation.
- SSH authentication testing.
- Final Lynis auditing.

The screenshots in `Network_Hardening_Screenshot/` provide evidence of the practical implementation and testing.

## Results

The report documents the following major security improvements:

| Metric | Before | After |
|---|---:|---:|
| External open ports | 3 | 0 |
| Network segmentation | Flat | VLAN-based |
| IDS/IPS coverage | None | WAN + LAN |
| Ubuntu Lynis hardening index | 62 | 68 in final documented audit |

The final documented Lynis result was **68**, below the project's target of 80. This is important: the project did not achieve every target, but the audit confirmed implementation of several major security controls and identified additional hardening opportunities.

## Findings Addressed

The project addressed findings including:

- pfSense WebGUI exposure.
- Default allow-all LAN behavior.
- Lack of IDS/IPS.
- Disabled Ubuntu UFW.
- SSH password authentication.
- Root SSH access.
- Disabled unattended upgrades.
- Flat network topology.
- Lack of DNS threat filtering.
- Weak TLS configuration.

## Remaining Findings and Recommendations

The report identifies several areas for future improvement:

- Replace self-signed certificates with internal CA-signed certificates.
- Deploy centralized logging/SIEM such as Wazuh or ELK.
- Implement and regularly test encrypted backups.
- Evaluate pfSense HA/CARP.
- Deploy endpoint detection/monitoring.
- Establish scheduled vulnerability scanning.
- Further improve Ubuntu hardening based on remaining Lynis recommendations.

## Project Challenges and Limitations

### Hardware Resource Constraints

The available host resources made it difficult to run pfSense, Ubuntu and an additional Kali/OpenVAS environment simultaneously. Running multiple VMs caused high memory consumption, reduced responsiveness and occasional freezes.

**Mitigation:** The laboratory was redesigned so that only the required systems were run at each stage, and lightweight tools were preferred where appropriate.

### OpenVAS/Greenbone Deployment

The original plan included Greenbone OpenVAS Community Edition. Its resource requirements, database synchronization and initialization overhead were not suitable for the available lab environment.

**Mitigation:** OpenVAS was replaced with ProjectDiscovery Nuclei for a lighter vulnerability-scanning workflow.

Nuclei does **not** provide the same breadth as a full authenticated vulnerability management platform. Its results should therefore be interpreted as a lightweight security assessment rather than a complete enterprise vulnerability audit.

### Virtual Network Configuration

VirtualBox adapter assignments, VLAN configuration and interface addressing caused communication problems during the initial setup.

**Mitigation:** Interfaces and addressing were reconfigured, followed by connectivity validation using ping, SSH and Nmap.

### Nuclei Template Installation

Nuclei template installation through Git experienced interrupted downloads and incomplete clone operations.

**Mitigation:** The current template archive was downloaded manually through Firefox, extracted locally and configured for scanning.

### Internet and DNS Problems

The Ubuntu VM experienced intermittent DNS resolution and network connectivity problems during installation and updates.

**Mitigation:** VirtualBox network adapter settings and DNS configuration were corrected before continuing.

### Laboratory Scope

The project was conducted in a controlled virtual lab rather than an enterprise production environment. Therefore, large-scale, geographically distributed and enterprise-grade testing was outside the scope of the implementation.

## Lessons Learned

The project demonstrated that effective network security requires layered controls rather than reliance on a single product.

Key lessons included:

- Firewall hardening must be combined with host hardening.
- Network segmentation reduces unnecessary trust between systems.
- IDS/IPS requires tuning to avoid false positives.
- Resource constraints directly affect security tooling choices.
- Lightweight tools can provide useful assessment evidence in constrained labs.
- Security testing should validate the controls that were actually implemented.
- Documentation and evidence are essential parts of a security project.
- Security findings should be reported honestly, including controls that remain incomplete.

## Repository Structure

```text
network-hardening-guide-capstone/
│
├── Network_Hardening_Report.docx
├── Network_Hardening_Screenshot/
│   └── project evidence screenshots
├── .gitignore
└── README.md
```

## Evidence

The full technical guide and security assessment report is available in:

`Network_Hardening_Report.docx`

Practical screenshots are stored in:

`Network_Hardening_Screenshot/`

The repository deliberately excludes private keys, passwords, tokens and other sensitive credentials.

## Conclusion

This capstone demonstrates a practical defense-in-depth approach to network hardening in a constrained virtualized environment.

The implementation combined pfSense perimeter security, Ubuntu host hardening, VLAN segmentation, Suricata monitoring, pfBlockerNG threat filtering, WireGuard remote administration and multiple security assessment tools.

The project also demonstrates an important real-world cybersecurity principle: security assessments must account for technical limitations and clearly distinguish between what was successfully validated and what remains for future improvement.

## Author

**Adetugbo Taiwo**

3MTT Next Gen Cohort  
Cybersecurity Track

GitHub repository:

https://github.com/masterayomi/network-hardening-guide-capstone
