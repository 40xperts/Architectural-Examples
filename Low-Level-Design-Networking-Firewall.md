# Low-Level Design Document: Networking and Firewall Equipment

## Document Information
- **Document Title**: Low-Level Design - Networking and Firewall Infrastructure
- **Version**: 1.0
- **Date**: September 22, 2025
- **Author**: Network Engineering Team
- **Classification**: Internal
- **Reference HLD**: High-Level Design Document v1.0

## Table of Contents
1. [Technical Overview](#technical-overview)
2. [Equipment Specifications](#equipment-specifications)
3. [Network Configuration](#network-configuration)
4. [Firewall Configuration](#firewall-configuration)
5. [VLAN Design](#vlan-design)
6. [Routing Configuration](#routing-configuration)
7. [Security Policies](#security-policies)
8. [Monitoring and Logging](#monitoring-and-logging)
9. [Quality of Service (QoS)](#quality-of-service-qos)
10. [Backup and Recovery](#backup-and-recovery)
11. [Maintenance Procedures](#maintenance-procedures)
12. [Testing and Validation](#testing-and-validation)

## Technical Overview

This low-level design document provides detailed technical specifications, configurations, and implementation procedures for the networking and firewall infrastructure as outlined in the high-level design document.

### Design Assumptions
- Maximum concurrent users: 1,000
- Peak bandwidth requirement: 10 Gbps
- Number of VLANs: 20-30
- Number of firewall rules: 500-1,000
- Management protocols: SNMP v3, SSH, HTTPS

## Equipment Specifications

### Edge Firewall Cluster
**Primary Firewall: FortiGate 3000D**
- **Throughput**: 52 Gbps firewall, 28 Gbps IPS
- **Concurrent Sessions**: 24 million
- **New Sessions/sec**: 1.6 million
- **Interfaces**: 2x 100GE QSFP28, 16x 10GE SFP+, 16x GE RJ45
- **Memory**: 64 GB RAM, 960 GB SSD
- **Power**: Dual 1,600W PSU (redundant)
- **High Availability**: Active-Passive cluster configuration

**Secondary Firewall: FortiGate 3000D** (Identical specifications)

### Core Switch Stack
**Primary Core Switch: Cisco Catalyst 9500-48Y4C**
- **Switching Capacity**: 3.6 Tbps
- **Ports**: 48x 25GE SFP28, 4x 100GE QSFP28
- **Stacking**: 8-unit stack capacity
- **Buffer Memory**: 32 MB shared memory
- **Routing Table**: 128K IPv4, 64K IPv6 routes
- **Power**: 1,100W AC PSU (redundant)
- **StackWise-480**: 480 Gbps stack bandwidth

**Secondary Core Switch: Cisco Catalyst 9500-48Y4C** (Identical specifications)

### Distribution Switches
**Building Distribution: Cisco Catalyst 9300-48T**
- **Switching Capacity**: 176 Gbps
- **Ports**: 48x 1GE RJ45, 4x 10GE SFP+
- **Uplink**: 2x 10GE fiber to core
- **MAC Address Table**: 32K entries
- **Power**: PoE+ 715W budget
- **Stacking**: 8-unit stack capacity

### Access Switches
**User Access: Cisco Catalyst 9200-48P**
- **Ports**: 48x 1GE PoE+ RJ45, 4x 10GE SFP+
- **PoE Budget**: 740W total
- **Switching Capacity**: 176 Gbps
- **MAC Address Table**: 16K entries
- **Uplink**: 2x 10GE fiber to distribution

### Wireless Infrastructure
**Wireless LAN Controller: Cisco Catalyst 9800-L**
- **AP Capacity**: 100 access points
- **Throughput**: 40 Gbps
- **Concurrent Clients**: 6,000
- **Interfaces**: 8x 1GE, 2x 10GE SFP+
- **Redundancy**: HA SSO support

**Access Points: Cisco Catalyst 9130AXI**
- **Standards**: Wi-Fi 6E (802.11ax)
- **Antennas**: 4x4:4 MIMO
- **Power**: 802.3at PoE+ (25.5W)
- **Throughput**: 2.9 Gbps aggregate
- **Bands**: 2.4 GHz, 5 GHz, 6 GHz

## Network Configuration

### IP Addressing Scheme
```
Network Segment           VLAN ID    Subnet              Gateway
Management Network        100        10.1.100.0/24       10.1.100.1
Core Infrastructure       101        10.1.101.0/24       10.1.101.1
Corporate Users          110        10.1.110.0/22       10.1.110.1
Engineering              120        10.1.120.0/24       10.1.120.1
Finance                  130        10.1.130.0/24       10.1.130.1
HR                       140        10.1.140.0/24       10.1.140.1
Marketing                150        10.1.150.0/24       10.1.150.1
Server Farm              200        10.1.200.0/23       10.1.200.1
DMZ Web Servers          210        10.1.210.0/24       10.1.210.1
DMZ Application          220        10.1.220.0/24       10.1.220.1
Guest Network            300        192.168.100.0/24    192.168.100.1
Wireless Management      400        10.1.250.0/24       10.1.250.1
```

### Core Switch Configuration

#### Interface Configuration
```bash
# Core Switch 1 - Uplink to Firewall
interface TenGigabitEthernet1/0/1
 description "Uplink to FortiGate-Primary"
 switchport mode trunk
 switchport trunk allowed vlan 100,110,120,130,140,150,200,210,220,300
 spanning-tree portfast trunk
 storm-control broadcast level 10.00
 storm-control multicast level 10.00

# Core Switch 1 - Inter-switch Link
interface TenGigabitEthernet1/0/2
 description "ISL to Core-Switch-2"
 switchport mode trunk
 switchport trunk allowed vlan all
 channel-group 1 mode active

# VLAN Interface Configuration
interface Vlan100
 description "Management Network"
 ip address 10.1.100.2 255.255.255.0
 ip helper-address 10.1.200.10
 no shutdown

interface Vlan110
 description "Corporate Users"
 ip address 10.1.110.1 255.255.252.0
 ip helper-address 10.1.200.10
 ip access-group CORPORATE_IN in
 no shutdown
```

#### Spanning Tree Configuration
```bash
spanning-tree mode rapid-pvst
spanning-tree portfast default
spanning-tree extend system-id
spanning-tree vlan 1-4094 priority 4096

# Root bridge configuration for odd VLANs
spanning-tree vlan 100,110,130,150,210,300 priority 4096
spanning-tree vlan 101,120,140,200,220,400 priority 8192
```

#### OSPF Configuration
```bash
router ospf 1
 router-id 10.1.101.1
 area 0 authentication message-digest
 network 10.1.0.0 0.0.255.255 area 0
 passive-interface default
 no passive-interface Vlan101
 distance ospf external 110
```

## Firewall Configuration

### FortiGate Interface Configuration
```bash
# WAN Interface
config system interface
 edit "wan1"
  set vdom "root"
  set mode static
  set ip 203.0.113.10 255.255.255.248
  set allowaccess ping https ssh
  set type physical
  set role wan
 next

# LAN Interface
 edit "internal"
  set vdom "root"
  set mode static
  set ip 10.1.101.1 255.255.255.0
  set allowaccess ping https ssh
  set type physical
  set role lan
 next
end
```

### High Availability Configuration
```bash
config system ha
 set group-name "FW-Cluster"
 set mode a-p
 set hbdev "ha1" 50
 set hbdev "ha2" 50
 set session-pickup enable
 set session-pickup-connectionless enable
 set session-pickup-nat enable
 set override disable
 set priority 200
 set unicast-hb enable
 set unicast-hb-peerip 169.254.1.2
end
```

### Security Policies
```bash
# Corporate to Internet
config firewall policy
 edit 1
  set name "Corporate-to-Internet"
  set srcintf "internal"
  set dstintf "wan1"
  set srcaddr "Corporate_Users"
  set dstaddr "all"
  set action accept
  set schedule "always"
  set service "HTTP" "HTTPS" "DNS" "FTP"
  set utm-status enable
  set av-profile "default"
  set ips-sensor "default"
  set application-list "default"
  set ssl-ssh-profile "certificate-inspection"
  set nat enable
 next

# DMZ to Internal - Restricted
 edit 2
  set name "DMZ-to-Internal"
  set srcintf "dmz"
  set dstintf "internal"
  set srcaddr "DMZ_Servers"
  set dstaddr "Database_Servers"
  set action accept
  set schedule "always"
  set service "MYSQL" "MSSQL" "ORACLE"
  set utm-status enable
  set ips-sensor "strict"
 next
end
```

### VPN Configuration
```bash
# IPSec VPN for Site-to-Site
config vpn ipsec phase1-interface
 edit "Site-B-VPN"
  set interface "wan1"
  set ike-version 2
  set local-gw 203.0.113.10
  set remote-gw 203.0.113.50
  set authmethod psk
  set psksecret "ComplexPreSharedKey123!"
  set proposal aes256-sha256
  set dhgrp 14
  set dpd-retryinterval 60
 next
end

config vpn ipsec phase2-interface
 edit "Site-B-VPN-P2"
  set phase1name "Site-B-VPN"
  set proposal aes256-sha256
  set dhgrp 14
  set auto-negotiate enable
  set src-subnet 10.1.0.0 255.255.0.0
  set dst-subnet 10.2.0.0 255.255.0.0
 next
end
```

## VLAN Design

### VLAN Configuration Table
| VLAN ID | Name | Purpose | IP Range | DHCP | Access |
|---------|------|---------|----------|------|--------|
| 100 | Management | Network device management | 10.1.100.0/24 | Static | Admin only |
| 101 | Infrastructure | Core network services | 10.1.101.0/24 | Static | Infrastructure |
| 110 | Corporate | General business users | 10.1.110.0/22 | DHCP | Standard users |
| 120 | Engineering | Development team | 10.1.120.0/24 | DHCP | Engineering |
| 130 | Finance | Financial applications | 10.1.130.0/24 | DHCP | Finance dept |
| 140 | HR | Human resources | 10.1.140.0/24 | DHCP | HR dept |
| 150 | Marketing | Marketing team | 10.1.150.0/24 | DHCP | Marketing |
| 200 | Servers | Production servers | 10.1.200.0/23 | Static | Server access |
| 210 | DMZ-Web | Public web servers | 10.1.210.0/24 | Static | Internet facing |
| 220 | DMZ-App | Application servers | 10.1.220.0/24 | Static | Restricted |
| 300 | Guest | Visitor access | 192.168.100.0/24 | DHCP | Internet only |
| 400 | Wireless-Mgmt | AP management | 10.1.250.0/24 | Static | WiFi infrastructure |

### Switch VLAN Configuration
```bash
# Core Switch VLAN Configuration
vlan 100
 name Management
vlan 101
 name Infrastructure
vlan 110
 name Corporate
vlan 120
 name Engineering
vlan 130
 name Finance
vlan 140
 name HR
vlan 150
 name Marketing
vlan 200
 name Servers
vlan 210
 name DMZ-Web
vlan 220
 name DMZ-App
vlan 300
 name Guest
vlan 400
 name Wireless-Management

# Access Port Configuration
interface range GigabitEthernet1/0/1-24
 switchport mode access
 switchport access vlan 110
 switchport port-security
 switchport port-security maximum 3
 switchport port-security violation restrict
 spanning-tree portfast
 spanning-tree bpduguard enable
```

## Routing Configuration

### OSPF Areas and Networks
```bash
# Core Router OSPF Configuration
router ospf 1
 router-id 10.1.101.1
 area 0 authentication message-digest
 area 10 authentication message-digest
 
 # Backbone area networks
 network 10.1.101.0 0.0.0.255 area 0
 network 10.1.100.0 0.0.0.255 area 0
 
 # Area 10 - User networks
 network 10.1.110.0 0.0.3.255 area 10
 network 10.1.120.0 0.0.0.255 area 10
 network 10.1.130.0 0.0.0.255 area 10
 network 10.1.140.0 0.0.0.255 area 10
 network 10.1.150.0 0.0.0.255 area 10
 
 # Passive interfaces
 passive-interface default
 no passive-interface GigabitEthernet1/0/1
 no passive-interface GigabitEthernet1/0/2
 
 # Distribute default route
 default-information originate
```

### Static Routes
```bash
# Default route via firewall
ip route 0.0.0.0 0.0.0.0 10.1.101.1

# Management network routes
ip route 10.1.100.0 255.255.255.0 10.1.101.1

# Backup routes for redundancy
ip route 10.2.0.0 255.255.0.0 10.1.101.2 200
```

## Security Policies

### Access Control Lists
```bash
# Corporate Users ACL
ip access-list extended CORPORATE_IN
 permit tcp 10.1.110.0 0.0.3.255 any eq 80
 permit tcp 10.1.110.0 0.0.3.255 any eq 443
 permit tcp 10.1.110.0 0.0.3.255 any eq 22
 permit udp 10.1.110.0 0.0.3.255 any eq 53
 permit icmp 10.1.110.0 0.0.3.255 any
 deny ip any any log

# Server Access ACL
ip access-list extended SERVER_ACCESS
 permit tcp 10.1.110.0 0.0.15.255 10.1.200.0 0.0.1.255 eq 80
 permit tcp 10.1.110.0 0.0.15.255 10.1.200.0 0.0.1.255 eq 443
 permit tcp 10.1.110.0 0.0.15.255 10.1.200.0 0.0.1.255 eq 3389
 permit tcp 10.1.120.0 0.0.0.255 10.1.200.0 0.0.1.255 eq 22
 deny ip any any log

# Management ACL
ip access-list extended MGMT_ACCESS
 permit tcp 10.1.100.0 0.0.0.255 any eq 22
 permit tcp 10.1.100.0 0.0.0.255 any eq 443
 permit udp 10.1.100.0 0.0.0.255 any eq 161
 permit icmp 10.1.100.0 0.0.0.255 any
 deny ip any any log
```

### Port Security Configuration
```bash
# Access Switch Port Security
interface range GigabitEthernet1/0/1-48
 switchport port-security
 switchport port-security maximum 3
 switchport port-security violation restrict
 switchport port-security aging time 10
 switchport port-security aging type inactivity
 switchport port-security mac-address sticky
```

### 802.1X Authentication
```bash
# Global 802.1X Configuration
aaa new-model
aaa authentication dot1x default group radius
aaa authorization network default group radius
aaa accounting dot1x default start-stop group radius

radius server ISE-Primary
 address ipv4 10.1.200.10 auth-port 1812 acct-port 1813
 key RadiusSecretKey123!
 
dot1x system-auth-control

# Interface 802.1X Configuration
interface range GigabitEthernet1/0/1-48
 authentication host-mode multi-auth
 authentication port-control auto
 authentication periodic
 authentication timer reauthenticate 3600
 mab
 dot1x pae authenticator
 spanning-tree portfast
```

## Monitoring and Logging

### SNMP Configuration
```bash
# SNMP v3 Configuration
snmp-server view NETWORK iso included
snmp-server view NETWORK 1.3.6.1.2.1.1 excluded
snmp-server group NETADMIN v3 priv read NETWORK write NETWORK
snmp-server user netmonitor NETADMIN v3 auth sha AuthPass123! priv aes 128 PrivPass123!

# SNMP ACL
access-list 10 permit 10.1.100.10
access-list 10 permit 10.1.100.11
snmp-server community public ro 10
snmp-server location "Data Center - Rack 10"
snmp-server contact "Network Operations <netops@company.com>"
```

### Syslog Configuration
```bash
# Syslog Configuration
logging buffered 16384 informational
logging host 10.1.100.20
logging host 10.1.100.21
logging trap informational
logging facility local0
logging source-interface Vlan100

# Service timestamps
service timestamps debug datetime msec localtime show-timezone
service timestamps log datetime msec localtime show-timezone
```

### NetFlow Configuration
```bash
# NetFlow v9 Configuration
ip flow-export version 9
ip flow-export destination 10.1.100.30 2055
ip flow-export source Vlan100
ip flow-cache timeout active 5
ip flow-cache timeout inactive 15

# Interface NetFlow
interface Vlan110
 ip flow ingress
 ip flow egress

interface Vlan200
 ip flow ingress
 ip flow egress
```

## Quality of Service (QoS)

### Traffic Classification
```bash
# QoS Class Maps
class-map match-all VOICE
 match dscp ef
class-map match-all VIDEO
 match dscp af41
class-map match-all CRITICAL_DATA
 match dscp af31
class-map match-all BEST_EFFORT
 match dscp default

# QoS Policy Map
policy-map WAN_QOS
 class VOICE
  priority percent 20
  set dscp ef
 class VIDEO
  bandwidth percent 30
  set dscp af41
 class CRITICAL_DATA
  bandwidth percent 25
  set dscp af31
 class BEST_EFFORT
  bandwidth percent 25
  set dscp default
```

### Interface QoS Application
```bash
# Apply QoS to WAN interface
interface GigabitEthernet0/0/1
 service-policy output WAN_QOS
 
# Apply QoS to user VLANs
interface Vlan110
 service-policy input CLASSIFY_TRAFFIC
```

## Backup and Recovery

### Configuration Backup
```bash
# Automated Backup Script
#!/bin/bash

# Device list
DEVICES="10.1.100.1 10.1.100.2 10.1.100.3 10.1.100.4"
BACKUP_DIR="/opt/network-backups"
DATE=$(date +%Y%m%d-%H%M%S)

for device in $DEVICES; do
    # Create device-specific directory
    mkdir -p $BACKUP_DIR/$device
    
    # Backup running configuration
    scp admin@$device:running-config $BACKUP_DIR/$device/running-config-$DATE
    
    # Backup startup configuration
    scp admin@$device:startup-config $BACKUP_DIR/$device/startup-config-$DATE
    
    # Compress old backups
    find $BACKUP_DIR/$device -name "*.cfg" -mtime +30 -exec gzip {} \;
    
    # Remove backups older than 90 days
    find $BACKUP_DIR/$device -name "*.gz" -mtime +90 -delete
done
```

### Recovery Procedures
```bash
# Configuration Recovery Steps
1. Boot device to ROMMON mode
2. Set network parameters:
   IP_ADDRESS=10.1.100.10
   IP_SUBNET_MASK=255.255.255.0
   DEFAULT_GATEWAY=10.1.100.1
   TFTP_SERVER=10.1.100.20

3. Download and boot recovery image:
   tftpdnld -r recovery.bin
   boot

4. Restore configuration:
   copy tftp://10.1.100.20/device-backup.cfg running-config
   copy running-config startup-config
```

## Maintenance Procedures

### Firmware Upgrade Process
```bash
# Pre-upgrade checklist
1. Verify current firmware version
2. Review release notes and compatibility
3. Schedule maintenance window
4. Backup current configuration
5. Prepare rollback procedure

# Upgrade steps for Cisco devices
1. Download firmware to device:
   copy tftp://10.1.100.20/cat9k_lite_iosxe.16.12.05.SPA.bin bootflash:

2. Verify file integrity:
   verify /md5 bootflash:cat9k_lite_iosxe.16.12.05.SPA.bin

3. Set boot variable:
   boot system bootflash:cat9k_lite_iosxe.16.12.05.SPA.bin

4. Save configuration and reload:
   write memory
   reload
```

### Health Check Procedures
```bash
# Daily Health Checks
show version
show environment all
show interfaces status
show spanning-tree summary
show ip route summary
show processes cpu sorted
show memory statistics

# Weekly Health Checks
show tech-support
show logging
show interfaces counters errors
show ip ospf neighbor detail
show port-security
show etherchannel summary
```

## Testing and Validation

### Network Connectivity Tests
```bash
# Ping Tests
ping 8.8.8.8 source 10.1.110.1
ping 10.1.200.10 source 10.1.110.1
ping 10.2.1.1 source 10.1.110.1

# Traceroute Tests
traceroute 8.8.8.8 source 10.1.110.1
traceroute 10.2.1.1 source 10.1.110.1

# Performance Tests
iperf3 -c 10.1.200.10 -t 60 -i 10
iperf3 -c 10.1.200.10 -u -b 100M -t 60
```

### Security Testing
```bash
# Port Scan Detection
nmap -sS -O 10.1.210.0/24
nmap -sU -p 53,161,500 10.1.200.0/23

# Vulnerability Scanning
nessus_scan -T policy_template -t 10.1.0.0/16

# Firewall Rule Testing
telnet 10.1.210.10 80
telnet 10.1.210.10 443
telnet 10.1.210.10 22
```

### Failover Testing
```bash
# HA Failover Test
1. Monitor active firewall sessions
2. Disconnect primary firewall power
3. Verify secondary firewall becomes active
4. Test connectivity from all VLANs
5. Restore primary firewall
6. Verify failback operation

# Link Redundancy Test
1. Identify primary uplink
2. Disconnect primary uplink
3. Verify traffic switches to backup
4. Monitor for any packet loss
5. Restore primary uplink
6. Verify load balancing resumes
```

### Performance Baseline
```bash
# Baseline Metrics to Collect
- Interface utilization (%)
- CPU utilization (%)
- Memory utilization (%)
- Packet loss (%)
- Latency (ms)
- Jitter (ms)
- Concurrent sessions
- Throughput (Mbps)

# Monitoring Commands
show interfaces | include rate
show processes cpu | include five
show memory statistics | include Used
show ip traffic | include drops
```

## Appendices

### Appendix A: IP Addressing Spreadsheet
[Detailed IP allocation table with all subnets, VLANs, and device assignments]

### Appendix B: Cable Documentation
[Complete cable run documentation with patch panel assignments]

### Appendix C: Configuration Templates
[Standard configuration templates for all device types]

### Appendix D: Troubleshooting Guide
[Common issues and resolution procedures]

### Appendix E: Contact Information
[Emergency contacts and vendor support information]

---

**Document Control**
- Review Cycle: Quarterly
- Next Review Date: December 22, 2025
- Technical Owner: Network Engineering Team
- Approved By: [Infrastructure Manager]
- Change Control: All changes require formal change request