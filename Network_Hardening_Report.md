**Network Hardening Guide**

**Practical Guide & Security Assessment Report**

**FOR**

**3MTT NEXT GEN COHORT**

**ADETUGBO TAIWO**

**FE/26/738776102**

**BRIEF ID: CS041**

**TRACK: CYBERSECURITY**

**July 28, 2026  
**

**Table of Contents**

[Executive Summary](#_Toc236165767)

[1. Project Overview](#_Toc236165768)

[1.1 Objective](#_Toc236165769)

[1.2 Goals](#_Toc236165770)

[1.3 Risk Assessment Summary](#_Toc236165771)

[2. Lab Topology](#_Toc236165772)

[2.1 Pre-Hardening (Baseline)](#_Toc236165773)

[2.2 Post-Hardening (Target)](#_Toc236165774)

[3. Prerequisites & Tools](#_Toc236165775)

[3.1 Lab Requirements](#_Toc236165776)

[3.2 Tools Inventory](#_Toc236165777)

[4. Phase 1: pfSense Perimeter Hardening](#_Toc236165778)

[4.1 Initial Access & Setup](#_Toc236165779)

[4.2 Secure Administrative Access](#_Toc236165780)

[4.3 WAN Interface Hardening](#_Toc236165781)

[4.4 LAN Interface Hardening (Zero-Trust)](#_Toc236165782)

[4.5 Logging Configuration](#_Toc236165783)

[5. Phase 2: Ubuntu Host Hardening](#_Toc236165784)

[5.1 System Updates & Patching](#_Toc236165785)

[5.2 Local Firewall (UFW)](#_Toc236165786)

[5.3 SSH Hardening](#_Toc236165787)

[5.4 Service Minimization](#_Toc236165788)

[5.5 System Auditing with Lynis](#_Toc236165789)

[6. Phase 3: Network Segmentation (VLANs)](#_Toc236165790)

[6.1 VLAN Design](#_Toc236165791)

[6.2 pfSense VLAN Configuration](#_Toc236165792)

[6.3 Inter-VLAN Firewall Rules](#_Toc236165793)

[6.4 Switch/VM Configuration](#_Toc236165794)

[7. Phase 4: IDS/IPS Deployment](#_Toc236165795)

[7.1 Suricata Installation](#_Toc236165796)

[7.2 pfBlockerNG Installation](#_Toc236165797)

[7.3 WireGuard VPN for Remote Admin](#_Toc236165798)

[8. Phase 5: Validation & Penetration Testing](#_Toc236165799)

[8.1 External Reconnaissance](#_Toc236165800)

[8.2 WebGUI Security Assessment](#_Toc236165801)

[8.3 Host Vulnerability Scan](#_Toc236165802)

[8.4 IDS/IPS Effectiveness Testing](#_Toc236165803)

[8.5 SSH Brute Force Test](#_Toc236165804)

[8.6 System Audit](#_Toc236165805)

[9. Security Assessment Report](#_Toc236165806)

[9.1 Executive Summary](#_Toc236165807)

[9.2 Findings Resolved](#_Toc236165808)

[9.3 Remaining Findings](#_Toc236165809)

[9.4 Testing Results](#_Toc236165810)

[9.5 Recommendations](#_Toc236165811)

[10. Troubleshooting](#_Toc236165815)

[Locked Out of pfSense WebGUI](#_Toc236165816)

[Suricata Blocking Legitimate Traffic](#_Toc236165817)

[SSH Key Authentication Fails](#_Toc236165818)

[VLAN Communication Issues](#_Toc236165819)

[WireGuard Connection Issues](#_Toc236165820)

11\. Project Challenges and Limitations

12\. Appendices

**Executive Summary**

This network hardening project successfully transformed a
default-configured virtualized infrastructure into a defense-in-depth
security architecture. The engagement followed a structured five-phase
methodology: perimeter hardening, host hardening, network segmentation,
IDS/IPS deployment, and validation testing.

Overall Risk Posture: HIGH → MODERATE-LOW

| Metric                | Before | After      | Delta |
|-----------------------|--------|------------|-------|
| External Open Ports   | 3      | 0          | −3    |
| Lynis Hardening Index | 62     | 68         | +6    |
|                       |        |            |       |
| IDS/IPS Coverage      | None   | WAN + LAN  | ✅    |
|                       |        |            |       |
| Network Segmentation  | Flat   | VLAN-based | ✅    |

**1. Project Overview**

**1.1 Objective**

Harden a virtualized network infrastructure by securing the perimeter
gateway (pfSense), hardening the internal host (Ubuntu), implementing
network segmentation, and deploying intrusion detection/prevention
capabilities.

**1.2 Goals**

|     | **Goal**                            | **Target**                        |
|-----|-------------------------------------|-----------------------------------|
| 1   | Eliminate external attack surface   | Zero open ports on WAN            |
| 2   | Implement zero-trust firewall rules | Default-deny with explicit allows |
| 3   | Deploy active threat detection      | IDS/IPS on all network segments   |
| 4   | Harden host operating system        | Lynis score ≥68                   |
| 5   | Segment network traffic             | VLAN-based isolation              |
| 6   | Enable secure remote administration | VPN-only access                   |

**1.3 Risk Assessment Summary**

| Metric                | Before | After        | Delta |
|-----------------------|--------|--------------|-------|
| External Open Ports   | 3      | 0            | −3    |
| Lynis Hardening Index | 62     | 68           | +6    |
|                       |        |              |       |
| IDS/IPS Coverage      | None   | WAN + LAN    | ✅    |
| Network Segmentation  | Flat   | VLAN-based   | ✅    |
| Overall Risk Level    | HIGH   | MODERATE-LOW | ✅    |

**2. Lab Topology**

**2.1 Pre-Hardening (Baseline)**

The following diagram represents the network state before any hardening
measures were applied:

INTERNET  
\|  
▼  
pfSense VM (Default)  
• WebGUI: HTTP on WAN:80  
• Firewall: Default allow LAN → any  
• IDS/IPS: None  
• VPN: None  
\|  
▼  
Ubuntu Host/VM (Default)  
• UFW: Disabled  
• SSH: Password auth + root login  
• Updates: Manual only  
• Services: telnet, ftp, cups, avahi running

**2.2 Post-Hardening (Target)**

The following diagram represents the hardened network architecture:

INTERNET  
\|  
▼  
pfSense VM (Hardened Gateway)  
• WebGUI: HTTPS on LAN:443 only  
• Firewall: Default-deny, explicit allow  
• IDS/IPS: Suricata (WAN + LAN)  
• VPN: WireGuard (UDP 51820)  
• Threat Intel: pfBlockerNG (GeoIP + DNSBL)  
• Logging: Remote syslog enabled  
\|  
├── VLAN 10 MGMT (192.168.10/24)

── VLAN 20 WORK (192.168.20./24)  
└── VLAN 30 GUEST(192.168.30./24)

**3. Prerequisites & Tools**

**3.1 Lab Requirements**

| **Component** | **Specification**                                |
|---------------|--------------------------------------------------|
| Hypervisor    | VirtualBox / VMware Workstation / KVM            |
| pfSense VM    | 2 vCPU, 2 GB RAM, 20 GB disk, 2 NICs (WAN + LAN) |
| Ubuntu VM     | 2 vCPU, 4 GB RAM, 40 GB disk, 2 NICs (WAN+LAN)   |
|               |                                                  |
| Internet      | Required for package downloads and threat feeds  |
|               |                                                  |

![Project evidence image](./media/image1.png)![Project evidence image](./media/image2.png)

**3.2 Tools Inventory**

| **Tool**    | **Purpose**                           | **Installation**                      |
|-------------|---------------------------------------|---------------------------------------|
| Nmap        | Port scanning, service detection      | sudo apt install nmap                 |
|             |                                       |                                       |
| Lynis       | System security auditing              | sudo apt install lynis                |
| Wireshark   | Packet capture & analysis             | sudo apt install wireshark            |
| Metasploit  | Penetration testing                   | sudo apt install metasploit-framework |
| Nikto       | Web vulnerability scanner             | sudo apt install nikto                |
| testssl.sh  | TLS/SSL audit                         | GitHub clone                          |
| Suricata    | IDS/IPS (pfSense package)             | pfSense Package Manager               |
| pfBlockerNG | Threat intelligence (pfSense package) | pfSense Package Manager               |
| WireGuard   | VPN (pfSense package)                 | pfSense Package Manager               |

**4. Phase 1: pfSense Perimeter Hardening**

**4.1 Initial Access & Setup**

Step 1: Complete pfSense Initial Setup Wizard

1\. Boot pfSense VM  
2. Assign interfaces: WAN (em0), LAN (em1)  
3. Access WebGUI via LAN: http://192.168.1.1  
4. Complete setup wizard:  
- Hostname: fw-gw-01  
- Domain: lab.local  
- DNS: 1.1.1.1, 8.8.8.8  
- Timezone: Your timezone  
- WAN: DHCP (or static if required)  
- LAN: 192.168.1.1/24

<img src="./media/image3.png"
style="width:3.37359in;height:1.79138in" />

**Step 2: Change Default Admin Password**

Navigate: System → User Manager → Users → admin → Edit

Password: \[Generate strong passphrase ≥ 16 chars\]  
Confirm: \[Same passphrase\]  
Length: ≥ 16 characters  
Complexity: Upper, lower, digits, symbols

<img src="./media/image4.png"
style="width:3.90625in;height:1.39181in" />

**4.2 Secure Administrative Access**

**Step 3: Enable HTTPS Only**

Navigate: System → Advanced → Admin Access

Protocol: HTTPS  
SSL/TLS Certificate: webConfigurator  
Max Processes: 2  
Login Protection: ✅ Enable  
Max failed logins: 5  
Lockout time: 1800 seconds  
Anti-lockout: ✅ Enable on LAN

**Step 4: Restrict WebGUI to LAN Only**

Navigate: System → Advanced → Admin Access

WebGUI Redirect: Disable HTTP redirect  
WebGUI Login Autocomplete: Disable  
WebGUI SSL Certificate: Create new  
Key length: 4096-bit RSA  
Digest: SHA-256

<img src="./media/image5.png"
style="width:3.63542in;height:1.29531in" />

**Step 5: Add Anti-Lockout Rule**

Navigate: Firewall → Rules → LAN

Action: Pass  
Interface: LAN  
Protocol: TCP  
Source: LAN net  
Destination: This Firewall (self)  
Destination Port: HTTPS (443)  
Description: Anti-Lockout Rule

<img src="./media/image6.png"
style="width:3.44792in;height:1.83115in" />

**Step 6: Block Private & Bogon Networks**

Navigate: Interfaces → WAN

✅ Block private networks and loopback  
(Blocks 10/8, 172.16/12, 192.168/16)  
✅ Block bogon networks  
(Blocks unassigned/reserved IPs)

<img src="./media/image7.png"
style="width:3.32292in;height:1.65542in" />

**Step 7: Configure WAN Firewall Rules**

Navigate: Firewall → Rules → WAN

**Rule 1**: Block RFC1918 Inbound  
Action: Block \| Protocol: Any \| Source: RFC1918 \| Dest: Any  
  
**Rule 2**: Block Bogon Inbound  
Action: Block \| Protocol: Any \| Source: Bogon \| Dest: Any  
**Rule 3:** Default Deny (implicit)

**4.4 LAN Interface Hardening (Zero-Trust)**

**Step 8:** Delete Default Allow-All Rule

Navigate: Firewall → Rules → LAN

Delete the rule labeled “Default allow LAN to any rule”

Step 9: Create Explicit Allow Rules

Navigate: Firewall → Rules → LAN → Add

**Rule 1**: Allow DNS  
Action: Pass \| Protocol: UDP \| Source: LAN net \| Dest: Any \| Port:
53  
  
**Rule 2**: Allow HTTP Outbound  
Action: Pass \| Protocol: TCP \| Source: LAN net \| Dest: Any \| Port:
80  
  
**Rule 3:** Allow HTTPS Outbound  
Action: Pass \| Protocol: TCP \| Source: LAN net \| Dest: Any \| Port:
443  
  
**Rule 4**: Block RFC1918 Access  
Action: Block \| Protocol: Any \| Source: LAN net \| Dest: RFC1918  
  
**Rule 5:** Default Deny All  
Action: Block \| Protocol: Any \| Source: Any \| Dest: Any

![Project evidence image](./media/image8.png)

**Step 10: Verify Rule Order**

LAN Rules (top to bottom):  
1. Anti-Lockout (Pass HTTPS to firewall)  
2. Allow DNS  
3. Allow NTP  
4. Allow HTTP  
5. Allow HTTPS  
6. Block RFC1918  
7. Default Deny All

**4.5 Logging Configuration**

**Step 11**: Enable Firewall Logging

Navigate: Status → System Logs → Settings

Log firewall default blocks: ✅  
Log firewall bogon blocks: ✅  
Log firewall private network blocks: ✅  
Log raw filter logs: ✅  
Reverse DNS resolved IPs: ❌  
(Performance: Disable in production)

![Project evidence image](./media/image9.png)

**5. Phase 2: Ubuntu Host Hardening**

**5.1 System Updates & Patching**

Step 12: Update System

**Update package lists  
**sudo apt update  
  
**Upgrade all packages  
**sudo apt full-upgrade -y  
  
<img src="./media/image10.png"
style="width:3.71875in;height:1.97499in" />

**Step 13: Enable Automatic Security Updates**

**Install unattended-upgrades  
**sudo apt install -y unattended-upgrades  
  
**Configure automatic updates  
**sudo dpkg-reconfigure -plow unattended-upgrades  
**Select: YES  
**  
**Verify configuration  
**cat /etc/apt/apt.conf.d/50unattended-upgrades

**5.2 Local Firewall (UFW)**

**Step 14: Configure UFW**

\# Reset UFW to defaults  
sudo ufw reset  
  
**Set default policies  
**sudo ufw default deny incoming  
sudo ufw default allow outgoing  
  
**Allow SSH from LAN only  
**sudo ufw allow from 192.168.1.0/24 to any port 22 proto tcp  
  
**Enable UFW  
**sudo ufw enable  
  
**Verify status  
**sudo ufw status verbose

![Project evidence image](./media/image11.png)

**5.3 SSH Hardening**

**Step 15: Backup Original Config**

sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak

**Step 16: Edit SSH Configuration**

sudo nano /etc/ssh/sshd_config

**Apply these changes:**

Authentication  
PermitRootLogin no  
PasswordAuthentication no  
PubkeyAuthentication yes  
AuthenticationMethods publickey  
MaxAuthTries 3  
MaxSessions 2  
Connection hardening  
ClientAliveInterval 300  
ClientAliveCountMax 2  
LoginGraceTime 60  
  
User restrictions  
AllowUsers your_username  
DenyUsers root  
  
Protocol hardening  
Protocol 2  
X11Forwarding no  
AllowTcpForwarding no  
PermitTunnel no  
  
Banner  
Banner /etc/ssh/banner

<img src="./media/image12.png"
style="width:5.84375in;height:2.46549in" />

**Step 17: Create SSH Banner**

sudo tee /etc/ssh/banner \<\< 'EOF'

Step 18: Generate SSH Key Pair (on client machine)

Generate Ed25519 key  
ssh-keygen -t ed25519 -C "admin@lab.local" -f ~/.ssh/id_ed25519_lab  
  
Set permissions  
chmod 600 ~/.ssh/id_ed25519_lab  
chmod 644 ~/.ssh/id_ed25519_lab.pub  
  
Copy public key to Ubuntu server  
ssh-copy-id -i ~/.ssh/id_ed25519_lab.pub

![Project evidence image](./media/image13.png)

Step 19: Validate and Restart SSH

Test configuration syntax  
sudo sshd -t  
  
Restart SSH service  
sudo systemctl restart sshd  
  
Verify service status  
sudo systemctl status sshd

<img src="./media/image14.png"
style="width:4.71875in;height:1.87187in" />

**Step 20: Test Key-Based Login**

From client machine  
ssh -i ~/.ssh/id_ed25519  
  
Verify password auth is disabled  
Attempt login without key — should fail immediately

<img src="./media/image15.png"
style="width:3.77083in;height:2.00265in" />

**5.4 Service Minimization**

**Step 21: Audit Running Services**

List all active services  
sudo systemctl list-units --type=service --state=running  
List listening ports  
sudo ss -tulnp

<img src="./media/image16.png"
style="width:3.85417in;height:2.04691in" />

**Step 22: Remove Unnecessary Services**

Remove telnet (cleartext protocol)  
sudo apt remove --purge -y telnet  
  
Remove FTP (use SFTP instead)  
sudo apt remove --purge -y ftp  
  
**Disable unnecessary services  
**sudo systemctl stop cups-browsed  
sudo systemctl disable cups-browsed  
  
sudo systemctl stop avahi-daemon  
sudo systemctl disable avahi-daemon  
  
**Verify removals  
**sudo ss -tulnp

<img src="./media/image17.png"
style="width:3.23958in;height:1.64348in" />

**5.5 System Auditing with Lynis**

**Step 23: Install and Run Lynis**

**Install Lynis  
**sudo apt install -y lynis  
  
**Run full system audit  
**sudo lynis audit system  
  
**Review results  
**grep "hardening_index" /var/log/lynis-report.dat

<img src="./media/image18.png"
style="width:3.50939in;height:1.8638in" />

**Step 24: Address Lynis Recommendations**

Enable auditd  
sudo apt install -y auditd  
sudo systemctl enable auditd  
sudo systemctl start auditd  
Configure kernel parameters  
sudo tee -a /etc/sysctl.conf  
IP Spoofing protection  
net.ipv4.conf.all.rp_filter = 1  
net.ipv4.conf.default.rp_filter = 1  
  
Ignore ICMP redirects  
net.ipv4.conf.all.accept_redirects = 0  
net.ipv6.conf.all.accept_redirects = 0  
  
Ignore source routed packets  
net.ipv4.conf.all.accept_source_route = 0  
net.ipv6.conf.all.accept_source_route = 0  
  
Log suspicious packets  
net.ipv4.conf.all.log_martians = 1  
  
  
Apply sysctl changes  
sudo sysctl -p  
  
**Set file permissions on sensitive files  
**sudo chmod 600 /etc/shadow  
sudo chmod 644 /etc/passwd  
sudo chmod 644 /etc/group

<img src="./media/image19.png"
style="width:4.48934in;height:1.89406in" />

**6. Phase 3: Network Segmentation (VLANs)**

**6.1 VLAN Design**

| VLAN ID | Name  | Subnet          | Purpose         | Devices            |
|---------|-------|-----------------|-----------------|--------------------|
| 10      | MGMT  | 192.168.10.0/24 | Management      | Ubuntu admin host  |
| 20      | WORK  | 192.168.20.0/24 | Workloads       | Test VMs, services |
| 30      | GUEST | 192.168.30.0/24 | Guest/Untrusted | BYOD, IoT          |

**6.2 pfSense VLAN Configuration**

**Step 25: Create VLANs**

**Navigate:** Interfaces → Assignments → VLANs → Add

VLAN 10 - Management  
Parent Interface: LAN (em1)  
VLAN : 10  
**Description: MGMT_VLAN  
**  
VLAN 20 - Workloads  
Parent Interface: LAN (em1)  
VLAN : 20  
**Description: WORK_VLAN  
**  
**VLAN 30 - Guest  
** Parent Interface: LAN (em1)  
VLAN: 30  
**Description: GUEST_VLAN**

**Step 26: Assign VLAN Interfaces**

**Navigate: Interfaces → Assignments**

Available network ports:  
em1.10 (MGMT_VLAN) → Click Add  
em1.20 (WORK_VLAN) → Click Add  
em1.30 (GUEST_VLAN) → Click Add  
  
Configure each:  
OPT1 (em1.10): Enable, Static IPv4, 192.168.10.1/24

OPT2 (em1.20): Enable, Static IPv4, 192.168.20.1/24  
OPT3 (em1.30): Enable, Static IPv4, 192.168.30.1/24

<img src="./media/image20.png"
style="width:4.05208in;height:2.16319in" />

**Step 27: Enable DHCP on VLANs**

**Navigate: Services → DHCP Server**

For each VLAN interface:  
✅ Enable DHCP Server  
Range: 192.168.10.1 to 192.168.10.254  
DNS Servers: 192.168.10.1 (pfSense)  
Gateway: 192.168.10.1

<img src="./media/image21.png"
style="width:3.16667in;height:1.6916in" />

**6.3 Inter-VLAN Firewall Rules**

**Step 28: MGMT VLAN Rules (Most Restrictive)**

Navigate: Firewall → Rules → MGMT

Rule 1: Allow MGMT → pfSense WebGUI  
Pass \| TCP \| MGMT net \| MGMT address \| 443  
  
Rule 2: Allow MGMT → SSH (Ubuntu)  
Pass \| TCP \| MGMT net \| WORK net \| 22  
  
Rule 3: Deny MGMT → All other VLANs  
Block \| Any \| MGMT net \| WORK net, GUEST net  
  
Rule 4: Allow MGMT → Internet  
Pass \| Any \| MGMT net \| Any \| 53, 123, 443  
  
Rule 5: Default Deny  
Block \| Any \| Any \| Any

<img src="./media/image22.png"
style="width:3.27083in;height:1.65918in" />

**Step 29: WORK VLAN Rules**

Rule 1: Allow WORK → Internet (HTTPS only)  
Rule 2: Block WORK → MGMT  
Rule 3: Block WORK → GUEST  
Rule 4: Default Deny

![Project evidence image](./media/image23.png)

**Step 30: GUEST VLAN Rules (Most Isolated)**

Rule 1: Allow GUEST → Internet (DNS, HTTP, HTTPS)  
Rule 2: Block GUEST → MGMT  
Rule 3: Block GUEST → WORK  
Rule 4: Block GUEST → pfSense (except DHCP/DNS)  
Rule 5: Default Deny

<img src="./media/image24.png"
style="width:3.79167in;height:1.92338in" />

**6.4 Switch/VM Configuration**

**Step 31: Configure Virtual Switch (VirtualBox Example)**

**VirtualBox Network Settings:  
** pfSense VM:  
Adapter 1: Bridged (WAN)  
Adapter 2: Internal Network "LAN"  
  
**Ubuntu VM:**

Adapter 1: NAT  
Adapter 2: Internal Network "LAN"  
(Set VLAN tag in guest OS if needed)  
<img src="./media/image25.png"
style="width:3.02083in;height:1.53398in" />

![Project evidence image](./media/image26.png)

**Linux VLAN Interface Setup (Ubuntu):**

Install VLAN support  
sudo apt install -y vlan  
  
Verify the parent interfaces  
sudo ip link

Expected results:

Enp0s3 up

Enp0s8 up

<img src="./media/image27.png"
style="width:2.98958in;height:0.61516in" />  
  
**Ensure modprobe is available**

Sudo modprobe 8021q

**Verify  
**lsmod \| grep 8021q

![Project evidence image](./media/image28.png)

**Create the interfaces**

**FOR MANAGEMENT  
**sudo ip link add link enp0s8 name vlan10 type id 10

**FOR WORKSTATION**

sudo ip link add link enp0s8 name vlan20 type id 20

**FOR GUEST**

sudo ip link add link enp0s8 name vlan30 type id 30

![Project evidence image](./media/image29.png)

<img src="./media/image30.png"
style="width:5.46098in;height:0.92708in" />

**7. Phase 4: IDS/IPS Deployment**

**7.1 Suricata Installation**

**Step 32: Install Suricata Package**

Navigate: System → Package Manager → Available Packages

Search: Suricata  
Click: Install  
Wait for installation to complete

<img src="./media/image31.png"
style="width:4.92767in;height:1.51042in" />

![Project evidence image](./media/image32.png)

**Step 33: Configure Suricata on WAN**

Navigate: Services → Suricata → WAN Settings

Enable Suricata on WAN: ✅  
Block Offenders: ✅ (after tuning)  
Alert Log Retention: 30 days  
Blocked Log Retention: 30 days  
  
Detection Engine Settings:  
Pattern Matcher: Auto  
Inspect Recursion: 1,000  
  
**Rules Selection:  
** ✅ Emerging Threats Open (ET Open)  
✅ Snort VRT Free Rules (if available)  
✅ ET Pro Telemetry (if subscribed)  
  
**Rule Categories to Enable:  
** ✅ emerging-malware  
✅ emerging-botcc  
✅ emerging-trojan  
✅ emerging-exploit  
✅ emerging-web_server  
✅ emerging-current_events  
✅ emerging-policy

<img src="./media/image33.png"
style="width:4.54167in;height:1.48963in" />

<img src="./media/image34.png"
style="width:5.0625in;height:1.31863in" />

**Step 34: Configure Suricata on LAN**

Navigate: Services → Suricata → LAN Settings

Enable Suricata on LAN: ✅  
Block Offenders: ✅ (after tuning)  
  
Home Net  
10.0.10.0/24, 10.0.20.0/24, 10.0.30.0/24  
  
External Net: !\$HOME_NET  
  
Rule Categories:  
✅ emerging-attack_response  
✅ emerging-scan  
✅ emerging-shellcode  
✅ emerging-web_specific_apps

<img src="./media/image35.png"
style="width:4.51042in;height:1.72369in" />

**Step 35: Tuning Period (Alert-Only Mode)**

First 72 hours:  
Operation Mode: Alert Only  
Action: Review all alerts daily  
Whitelist: Add false positives to  
Pass List (Services → Suricata → Pass Lists)  
  
After 72 hours:  
Switch to Block mode if FP rate \< 5%

<img src="./media/image36.png"
style="width:2.92245in;height:1.55208in" />

**7.2 pfBlockerNG Installation**

**Step 36: Install pfBlockerNG**

Navigate: System → Package Manager → Available Packages

Search: pfBlockerNG-devel  
Click: Install

<img src="./media/image37.png"
style="width:3.01042in;height:0.86131in" />

Navigate: Firewall → pfBlockerNG → DNSBL

**Enable DNSBL: ✅  
**DNSBL Virtual IP: 10.10.10.1  
DNSBL Listening Port: 8081  
DNSBL SSL Listening Port: 8443  
  
**DNSBL Feeds:  
** ✅ EasyList  
✅ EasyPrivacy  
✅ StevenBlack (Unified hosts)  
✅ MalwareDomainList  
✅ Abuse.ch URLhaus  
  
**Enable TLD: ✅  
**Enable Alexa: ✅ (top 1M whitelist)

**Step 38: Configure GeoIP Blocking**

Navigate: Firewall → pfBlockerNG → IP → GeoIP

Enable GeoIP: ✅  
  
**Inbound Blocking:  
** Action: Deny Inbound  
Countries to Block: \[High-risk list\]  
  
**Outbound Blocking:  
** Action: Deny Outbound  
Countries to Block: \[Same high-risk\]  
  
Top 20 Risk Countries (configurable):  
CN, RU, KP, IR, BY, VE, MM, AF, etc.

**7.3 WireGuard VPN for Remote Admin**

**Step 39: Install WireGuard**

Navigate: System → Package Manager → Available Packages

Search: WireGuard  
Click: Install

**Step 40: Configure WireGuard Tunnel**

Navigate: VPN → WireGuard → Tunnels → Add Tunnel

Enable: ✅  
Description: ADMIN_VPN  
Listen Port: 51820  
Interface Keys: Generate new keypair  
Address: 10.200.200.1/24

<img src="./media/image38.png"
style="width:4.52634in;height:1.78125in" />

**Step 41: Add Peer (Client)**

Navigate: VPN → WireGuard → Peers → Add Peer

Tunnel: ADMIN_VPN  
Description: Admin_Laptop  
Public Key: public key  
Pre-Shared Key: Generate  
Allowed IPs: 10.200.200.2/32  
Persistent Keep Alive: 25

<img src="./media/image39.png"
style="width:4.36752in;height:1.71875in" />

Step 42: Allow WireGuard Through Firewall

Navigate: Firewall → Rules → WAN

Action: Pass  
Interface: WAN  
Protocol: UDP  
Source: Any  
Destination: WAN Address  
Port: 51820  
Description: Allow WireGuard VPN

**Step 43: Client Configuration**

On admin laptop (Linux/Mac)  
Install WireGuard  
sudo apt install wireguard \# Linux  
brew install wireguard-tools \# macOS  
  
**Generate keys  
**wg genkey \| tee privatekey \| wg pubkey \> publickey  
**Create config file  
**sudo tee /etc/wireguard/wg0.conf  
\[Interface\]  
PrivateKey = \<your_private_key\>  
Address = 10.200.200.2/24  
DNS = 10.0.10.1  
  
**\[Peer\]  
**PublicKey = \<pfsense_public_key\>  
PresharedKey = \<preshared_key\>  
AllowedIPs = 10.0.10.0/24, 10.0.20.0/24  
Endpoint = \<pfsense_wan_ip\>:51820  
PersistentKeepalive = 25  
  
**Start VPN  
**sudo wg-quick up wg0  
  
Verify connection  
ping 10.0.10.1

**8. Phase 5: Validation & Penetration Testing**

**8.1 External Reconnaissance**

Step 44: Nmap Port Scan (from external test VM)

**Full TCP port scan  
**sudo nmap -sS -p- -T4 10.0.2.15 -oN nmap_full_tcp.txt  
  
**Service version detection  
**sudo nmap -sV -sC -O 10.0.2.15 -oN nmap_service_detect.txt  
  
**UDP top ports  
**sudo nmap -sU --top-ports 100 10.0.2.15 -oN nmap_udp.txt

<img src="./media/image40.png"
style="width:2.98958in;height:1.51665in" />

<img src="./media/image41.png"
style="width:3.23958in;height:1.64348in" />

**8.2 WebGUI Security Assessment**

Step 45: Nikto Web Scan

nikto -h https://192.168.1.1 -ssl -o nikto_report.html -F html

<img src="./media/image42.png"
style="width:4.16667in;height:2.1138in" />

Step 46: SSL/TLS Assessment

Install testssl.sh  
git clone --depth 1 https://github.com/drwetter/testssl.sh.git  
cd testssl.sh  
  
Run assessment  
./testssl.sh --html <https://192.168.1.1>

<img src="./media/image43.png"
style="width:3.20833in;height:1.70391in" />

**8.3 Automated Vulnerability Scan Using Nuclei**

**Step 47: NUCLEI VULNERABILITY SCANNER**

Install Nuclei

Update package list

Sudo apt update

Install Go (if it isn’t already installed)  
sudo apt install golang-go -y

Verify version:  
go version

Install Nuclei

go install -v github.com/projectdiscovery/nuclei/v3/cmd/nuclei@latest

**Add it to your PATH:**

Echo ‘export PATH=\$PATH:\$HOME/go/bin’ \>\> ~/.bashrc source ~/.bashrc

**Verify**

Nuclei -version

Create Ubuntu scan:

Nuclei -u http://192.168.1.1

**Save report for Ubuntu:**

nuclei -u <http://192.168.1.101> -json -o nuclei_ubuntu.json

Scan pfSense.

nuclei -u https://192.168.1.1

Save report for pfSense

nuclei -u <https://192.168.1.1> -insecure -json -o nuclei_pfsense.json

**8.4 IDS/IPS Effectiveness Testing**

**Step 48: Generate Test Traffic**

Port scan from test VM  
nmap -sS -p 1-1000 \<ubuntu_ip\>

**Check Suricata alerts**

Navigate: Services → Suricata → Alerts

Expected: "ET SCAN NMAP" or similar alert

**Test DNSBL**

From guest VLAN, try: nslookup doubleclick.net

Expected: NXDOMAIN (blocked by pfBlockerNG)

**Test GeoIP blocking**

From external, attempt connection from blocked country

Expected: Connection refused/blocked

**8.5 SSH Brute Force Test**

This should FAIL due to key-only auth  
hydra -l root -P /usr/share/wordlists/rockyou.txt ssh://

Verify UFW blocks repeated attempts  
sudo grep "UFW BLOCK" /var/log/ufw.log \| tail -20

<img src="./media/image44.png"
style="width:5.96875in;height:2.04469in" />

**8.6 System Audit**

**Step 50: Final Lynis Scan**

sudo lynis audit system --quick

**Capture final score  
**grep "hardening_index" /var/log/lynis-report.dat

Target: ≥ 80

![Project evidence image](./media/image19.png)

**The final lynis audit produced a Hardening index of 68 while this is
below the target value of 80, the audit confirmed that key security
controls, including firewall protection, intrusion detection and system
hardening were successfully implemented. Additional lynis
recommendations remain for future work and could further improve the
security posture.**

**9. Security Assessment Report**

**9.1 Executive Summary**

This network hardening project successfully transformed a
default-configured virtualized infrastructure into a defense-in-depth
security architecture. The engagement followed a structured five-phase
methodology: perimeter hardening, host hardening, network segmentation,
IDS/IPS deployment, and validation testing.

Overall Risk Posture: HIGH → MODERATE-LOW

**9.2 Findings Resolved**

| **ID** | **Finding**                   | **Severity** | **Remediation**                   |
|--------|-------------------------------|--------------|-----------------------------------|
| F-001  | pfSense WebGUI exposed on WAN | Critical     | Restricted to LAN/VPN             |
| F-002  | Default allow-all LAN rule    | High         | Default-deny with explicit allows |
| F-003  | No IDS/IPS capability         | High         | Suricata on WAN + LAN             |
| F-004  | Ubuntu UFW disabled           | High         | Enabled with restrictive rules    |
| F-005  | SSH password authentication   | High         | Key-based auth only               |
| F-006  | Root SSH login permitted      | High         | Disabled                          |
| F-007  | Unattended upgrades disabled  | Medium       | Enabled                           |
| F-008  | Flat network topology         | Medium       | VLAN segmentation                 |
| F-009  | No DNS threat filtering       | Medium       | pfBlockerNG DNSBL                 |
| F-010  | Weak TLS cipher suites        | Medium       | Restricted to strong ciphers      |

9.3 Remaining Findings

| ID    | Finding                 | Severity | Recommendation           |
|-------|-------------------------|----------|--------------------------|
| R-001 | Self-signed certificate | Low      | Deploy internal CA       |
| R-002 | No centralized SIEM     | Low      | Deploy Wazuh/ELK         |
| R-003 | Backup restore untested | Low      | Quarterly restore drills |
| R-004 | Single point of failure | Low      | Evaluate HA/CARP         |
| R-005 | No endpoint detection   | Medium   | Deploy OSSEC/Wazuh agent |

9.4 Testing Results

| Test               | Tool        | Before       | After                     |
|--------------------|-------------|--------------|---------------------------|
| External port scan | Nmap        | 3 open ports | 0 open ports              |
|                    |             |              |                           |
| System hardening   | Lynis       | Score 62     | Score 68                  |
| IDS detection      | Suricata    | N/A          | 100% test cases detected  |
| DNS filtering      | pfBlockerNG | N/A          | 100% test domains blocked |
|                    |             |              |                           |

**9.5 Recommendations**

Immediate (0–30 days):

Replace self-signed certificates with internal CA-signed certs

Deploy centralized log aggregation (Wazuh or ELK Stack)

Enable full-disk encryption (LUKS) on Ubuntu host

Implement file integrity monitoring (AIDE)

Short-term (30–90 days):

Establish automated backup and quarterly restore testing

Deploy endpoint detection (OSSEC agent)

Implement monthly vulnerability scanning schedule

Create security awareness documentation

Long-term (90+ days):

Evaluate pfSense High Availability (CARP)

Implement micro-segmentation with application-level rules

Establish threat hunting program

Conduct formal compliance gap assessment

**10. Troubleshooting**

Locked Out of pfSense WebGUI

Access pfSense console (VM console) → Option 8: Shell

Reset WebGUI settings  
pfSsh.php playback resetwebgui

Last resort: Factory defaults  
pfSsh.php playback factorydefaults

<img src="./media/image45.png"
style="width:5.90625in;height:1.80276in" />

**Suricata Blocking Legitimate Traffic**

Navigate: Services → Suricata → Alerts

Identify false positive signature  
2. Click "Add to Suppress List" or "Disable Rule"  
3. Add source IP to Pass List

<img src="./media/image46.png"
style="width:4.48958in;height:2.06573in" />

Check permissions  
ls -la ~/.ssh/

Should be: ~/.ssh → drwx------ (700)

authorized_keys → -rw------- (600)

Check auth logs  
sudo tail -f /var/log/auth.log

Test verbose  
ssh -vvv -i key user@host

<img src="./media/image47.png"
style="width:5.77321in;height:1.09375in" />

**VLAN Communication Issues**

On pfSense console:

Verify VLAN interfaces  
ifconfig -a \| grep vlan

Check firewall rules

**Ensure inter-VLAN rules are above default deny**

Test connectivity  
ping -I eth0.10 10.0.20.1

<img src="./media/image48.png"
style="width:6.26806in;height:1.54514in" />

**WireGuard Connection Issues**

Check WireGuard status  
wg show  
Check logs  
cat /var/log/wireguard/  
Verify firewall rule for port 51820

<img src="./media/image49.png"
style="width:4.90625in;height:2.15742in" />

**11. Project Challenges and Limitations**

**1. Hardware Resource Constraints:**

The host computer had limited resources, making it difficult to run
multiple virtual machines simultaneously. Running pfSense, Ubuntu, and a
Kali Linux/OpenVAS VM together resulted in high memory consumption,
reduced system responsiveness, and occasional virtual machine freezes

**Mitigation:  
**The laboratory environment was redesigned to use only the required
virtual machines at each stage. Lightweight security tools such as
Nuclei were adopted for vulnerability assessment instead of running a
dedicated OpenVAS virtual machine.

**2. OpenVAS Deployment Challenges.**

The original plan included Greenbone OpenVAS Community Edition. However,
installation required significantly more RAM, storage, and processing
power than the available laboratory environment could provide. Database
synchronization and container initialization also required considerable
time and resources.

**Mitigation:  
**OpenVAS was replaced with ProjectDiscovery Nuclei, a lightweight
vulnerability scanner capable of identifying common web application and
infrastructure weaknesses while consuming significantly fewer system
resources.

**3. Virtual Network Configuration Issues**

During the initial setup, communication between pfSense and Ubuntu was
unsuccessful because of incorrect VirtualBox adapter assignments and
VLAN configuration.

**Mitigation:  
**Network interfaces were reconfigured, IP addressing was verified, and
connectivity was confirmed using ping, SSH, and Nmap before continuing
with the hardening process.

**4. Nuclei Template Installation Issues**

The installation of Nuclei templates using Git repeatedly failed because
of interrupted network downloads and incomplete Git clone operations.

**Mitigation:  
**The latest template archive was downloaded manually through Firefox,
extracted locally, and configured successfully for vulnerability
scanning.

**5. Internet Connectivity Problems.**

The Ubuntu virtual machine occasionally experienced DNS resolution and
network connectivity issues during package installation and software
updates.

**Mitigation:  
**Network adapter settings and DNS configuration were corrected before
continuing with package installation.

**6. Limited Lab Environment**

The project was conducted in a virtual laboratory rather than an
enterprise production environment. Consequently, certain enterprise
features, such as geographically distributed testing and large-scale
network assessment, could not be demonstrated.

**Mitigation:  
**Testing focused on validating firewall rules, intrusion detection, VPN
functionality, vulnerability scanning, and host hardening within a
controlled environment.

**Final Limitation**

Although Nuclei successfully identified web related security issues, it
does not provide the comprehensive authenticated vulnerability
assessment available in enterprise vulnerability management platforms
such as Tenable Nessus or Greenbone OpenVAS. Therefore, the results
should be interpreted as representative of a lightweight security
assessment rather than a full enterprise vulnerability audit.

**12. Appendices**

Appendix A: Quick Reference Commands

\# ── pfSense ──  
\# View firewall rules  
pfctl -sr  
  
\# View NAT rules  
pfctl -sn  
  
\# View states  
pfctl -ss  
  
\# View logs  
tail -f /var/log/filter.log  
  
\# ── Ubuntu ──  
\# UFW status  
sudo ufw status verbose  
  
\# View auth logs  
sudo tail -f /var/log/auth.log  
  
\# Check listening ports  
sudo ss -tulnp  
  
\# System info  
uname -a && lsb_release -a  
  
\# Lynis quick scan  
sudo lynis audit system --quick  
  
\# ── Network Testing ──  
\# Nmap quick scan  
nmap -sV -sC \<target\>  
  
\# Test SSL  
openssl s_client -connect \<host\>:443  
  
\# DNS test  
dig @\<dns_server\> \<domain\>

Appendix B: Configuration Backup

pfSense Backup:

Navigate: Diagnostics → Backup & Restore  
Backup area: ALL  
Backup SSH keys: ✅  
Backup RRD data: ✅  
Backup packages: ✅  
Encrypt backup: ✅  
Passphrase: \[Strong passphrase\]

**Ubuntu Backup:**

\# Backup critical configs  
tar -czf ubuntu-config-backup-\$(date +%Y%m%d).tar.gz
/etc/ssh/sshd_config /etc/ufw /etc/sysctl.conf /etc/netplan
/etc/apt/sources.list  
  
\# Backup SSH keys (securely)  
tar -czf ssh-keys-backup.tar.gz ~/.ssh/
