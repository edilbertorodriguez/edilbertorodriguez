# Hi, I'm Edilberto Rodriguez 👋

## Information Security • Linux Systems • Security Automation • Infrastructure Engineering

I'm a Computer Systems Engineering professor and hands-on security practitioner focused on Linux systems administration, security operations, automation, networking, and infrastructure security.

My technical portfolio is built around practical, production-inspired environments where I design systems, intentionally break them, troubleshoot failures, automate repetitive tasks, document procedures, and validate security controls.

My current focus is transitioning deeper into **Information Security Operations**, particularly the intersection of Linux, SSH, PKI, authentication, security automation, access control, and operational troubleshooting.

---

# 🛡️ Current Security Focus

I'm currently building hands-on experience around:

- Linux systems administration and troubleshooting
- Bash and Python security automation
- SSH infrastructure and authentication
- SSH host-key validation
- PKI and certificate management
- Root and Intermediate Certificate Authorities
- TLS troubleshooting and certificate validation
- YubiKey / FIDO2 hardware authentication
- Access control and privilege management
- Security service availability and health monitoring
- Security ticket troubleshooting workflows
- Technical runbooks and operational documentation
- Software and malware triage
- Windows security troubleshooting
- Defensive security operations

---

# ⭐ Featured Security Project

## 🔐 Security Automation Toolkit

A practical Linux security-operations toolkit built with Bash and Python for server validation, TLS certificate inspection, and SSH troubleshooting.

Repository:

➡️ https://github.com/edilbertorodriguez/security-automation

### Tools

#### `security-health-check.sh`

Remote Linux server health and security validation including:

- Host reachability
- SSH and HTTPS availability
- SSH and NGINX service status
- CPU, memory, and disk utilization
- Listening TCP ports
- Failed SSH authentication attempts
- Firewall visibility
- TLS certificate expiration
- PASS / WARN / ALERT / FAIL classifications

#### `certcheck.py`

TLS certificate inspection and validation tool supporting:

- Certificate subject and issuer inspection
- Serial number reporting
- Validity dates
- Remaining certificate lifetime
- Hostname verification
- Certificate expiration warnings
- TLS verification failures
- Network error handling
- Automation-friendly exit codes

#### `sshdiag.py`

Layered SSH diagnostic tool supporting:

- DNS/address resolution
- TCP connectivity testing
- SSH protocol banner validation
- SSH host-key retrieval
- SHA256 fingerprint calculation
- `known_hosts` validation
- Detection of unexpected SSH host-key changes

### Security Design

Interactive administrative access uses hardware-backed FIDO2/YubiKey authentication, while automation uses a separate SSH credential appropriate for non-interactive execution.

This preserves strong authentication for administrative sessions without weakening security controls simply to make automation easier.

---

# 🔑 Authentication, SSH & PKI Lab

Built a multi-system security lab to practice enterprise-style authentication and certificate management.

Architecture:

    sec-admin01
         |
         +---- SSH Administration
         |
         +---- TLS Validation
         |
         v
    sec-server01
         |
         +-- OpenSSH
         +-- NGINX
         +-- TLS Certificate
         |
         v
    PKI Hierarchy

PKI hierarchy:

    Root CA
       |
       v
    Intermediate CA
       |
       v
    sec-server01 Certificate

Hands-on scenarios included:

- Ed25519 SSH authentication
- SSH key permissions and ownership failures
- Wrong-key authentication
- Wrong-user authentication
- Locked accounts
- SSH service failures
- Alternate SSH ports
- SSH hardening
- Changed SSH host-key detection
- FIDO2-backed SSH authentication
- Primary and backup hardware security keys
- Root CA creation
- Intermediate CA creation
- Certificate Signing Requests
- SAN validation
- TLS hostname mismatch
- Expired certificates
- Untrusted certificate chains
- Missing intermediate certificates
- NGINX TLS deployment

---

# 🔐 Hardware Security Keys

Hands-on experience with:

- YubiKey 5C NFC
- Yubico Security Key C NFC
- FIDO2
- Hardware-backed OpenSSH credentials
- FIDO2 PINs
- User-presence verification
- Primary and backup security-key enrollment
- Authentication failure troubleshooting
- Hardware-backed credential recovery scenarios

---

# 🐧 Linux Systems & Security Operations

Hands-on Linux administration includes:

- Ubuntu Server
- Linux CLI
- systemd
- systemd socket activation
- SSH
- journalctl
- Process inspection
- PID / PPID relationships
- Process trees
- User and group administration
- Filesystem permissions
- Service troubleshooting
- Network socket inspection
- DNS troubleshooting
- TCP/IP troubleshooting
- Package management
- Security hardening

Operational troubleshooting tools include:

- `systemctl`
- `journalctl`
- `ss`
- `ip`
- `dig`
- `getent`
- `curl`
- `openssl`
- `ssh`
- `ssh-keygen`
- `ssh-keyscan`
- `tcpdump`

---

# ⚙️ Security Automation

## Bash

Built scripts for:

- Server health validation
- Remote service inspection
- Resource utilization monitoring
- Authentication-log analysis
- Listening-port inspection
- TLS certificate expiration monitoring

## Python

Built security utilities for:

- TLS certificate inspection
- Hostname validation
- Certificate lifetime monitoring
- SSH connectivity diagnostics
- SSH host-key fingerprinting
- `known_hosts` comparison
- Structured error handling
- Automation-friendly exit codes

---

# 🏗️ Infrastructure Engineering Background

My security work is supported by hands-on infrastructure engineering experience.

## Terraform + Proxmox

Production-inspired Infrastructure as Code environment for automated Ubuntu Server deployment.

Highlights:

- Reusable Terraform modules
- Proxmox API integration
- Cloud-Init
- QEMU Guest Agent
- Dynamic IP discovery
- Automated Ansible inventory
- Post-deployment validation
- Infrastructure lifecycle management

Repository:

➡️ https://github.com/edilbertorodriguez/terraform-proxmox-lab

---

## Ansible

Agentless Linux configuration-management environment.

Highlights:

- Modular Ansible roles
- Inventory-driven configuration
- Linux administration
- SSH-based management
- Security hardening
- Idempotent automation
- Configuration validation
- GitHub Actions CI

Repository:

➡️ https://github.com/edilbertorodriguez/ansible-homelab

---

## Puppet

Centralized desired-state configuration-management environment.

Highlights:

- Puppet Server / Agent architecture
- Puppet Certificate Authority
- TLS agent enrollment
- Hiera
- Reusable Puppet modules
- SSH configuration management
- Configuration drift detection
- Automated remediation
- GitHub Actions validation

Repository:

➡️ https://github.com/edilbertorodriguez/puppet-homelab

---

# 🌐 Networking

Hands-on networking experience includes:

- TCP/IP
- IPv4
- VLANs
- 802.1Q trunking
- Inter-VLAN routing
- ACLs
- DNS
- DHCP
- NAT
- OSPF
- Rapid PVST+
- Spanning Tree
- EtherChannel / LACP
- Network segmentation
- Packet analysis
- Cisco IOS
- Cisco Modeling Labs
- Packet Tracer

I am continuing to develop deeper Cisco networking knowledge through CCNA-focused labs.

---

# 🔎 Security & Monitoring Lab

Technologies deployed or used in my security lab include:

- Wazuh
- Security Onion
- Velociraptor
- MISP
- Wireshark
- Nmap
- OpenSSL
- Linux audit framework
- UFW
- Fail2ban
- YubiKey
- FIDO2

My lab is intentionally used to reproduce failures, investigate behavior, validate hypotheses, and practice structured troubleshooting.

---

# 🪟 Windows Security

Hands-on Windows infrastructure experience includes:

- Windows Server
- Active Directory Domain Services
- Windows domain membership
- Users and groups
- Group Policy
- Local administrator delegation
- Account lockout troubleshooting
- Authentication troubleshooting
- Windows security administration

Additional Windows security troubleshooting labs are currently in development.

---

# 🧪 Current Security Operations Roadmap

## Completed

- ✅ Linux administration and troubleshooting lab
- ✅ SSH infrastructure and troubleshooting
- ✅ SSH security hardening
- ✅ PKI / certificate-management lab
- ✅ Root and Intermediate CA architecture
- ✅ TLS failure and troubleshooting scenarios
- ✅ YubiKey / FIDO2 hardware authentication
- ✅ Backup hardware-key recovery scenario
- ✅ Bash security health-check automation
- ✅ Python TLS certificate validator
- ✅ Python SSH diagnostic utility
- ✅ Security Automation GitHub repository

## In Progress / Next

- 🔄 Windows security troubleshooting
- ⏳ Software and malware triage
- ⏳ Security ticket simulations
- ⏳ Security runbooks and troubleshooting documentation
- ⏳ Identity and access-control scenarios
- ⏳ Security tooling operations
- ⏳ Integrated security-operations capstone

---

# 📜 Certifications & Development

### Certified

- ✅ Blue Team Level 1 (BTL1)

### Currently Developing

- Cisco CCNA networking knowledge and labs
- CompTIA Security+
- CompTIA CySA+ — planned

---

# 👨‍🏫 Teaching & Technical Leadership

Alongside my technical projects, I have more than a decade of university-level teaching experience in Computer Systems Engineering.

Areas include:

- Computer Networks
- Linux Administration
- Cybersecurity
- Systems Administration
- Cloud Connectivity
- Programming

I have also designed and delivered hands-on cybersecurity training covering:

- Network monitoring
- Linux and Windows log analysis
- Phishing
- Vulnerability assessment
- Wazuh
- Security Onion
- Wireshark
- Nmap
- Incident response
- Security governance

This background has strengthened my ability to:

- Communicate technical concepts clearly
- Document procedures
- Build troubleshooting guides
- Work methodically through technical problems
- Train technical and non-technical users
- Continuously learn unfamiliar systems

---

# 🛠️ Core Technical Skills

### Security

- Defensive Security
- Security Operations
- Authentication
- Access Control
- SSH Security
- PKI
- TLS
- FIDO2
- YubiKey
- Security Monitoring
- Log Analysis
- Incident Investigation
- Linux Hardening

### Systems

- Linux
- Ubuntu Server
- Windows Server
- Active Directory
- systemd
- NGINX
- Proxmox VE

### Automation

- Bash
- Python
- Terraform
- Ansible
- Puppet
- Git
- GitHub
- GitHub Actions

### Networking

- TCP/IP
- VLANs
- Routing
- Switching
- DNS
- DHCP
- ACLs
- OSPF
- STP
- EtherChannel

---

# 💼 Professional Focus

I'm particularly interested in roles involving:

- Information Security
- Security Operations
- Security Engineering
- Linux Security
- Security Automation
- Identity and Access Management
- Infrastructure Security
- Systems Security
- Blue Team Operations
- Mission-critical technology environments

---

# 💡 Engineering Philosophy

I learn best by building real systems, breaking them intentionally, collecting evidence, troubleshooting the failure, fixing the root cause, automating repeatable tasks, and documenting what I learned.

My goal is not simply to make a technology work.

I want to understand:

- why it works
- how it fails
- how to diagnose it
- how to secure it
- how to automate it
- how to explain it clearly

---

> Build it. Break it. Investigate it. Secure it. Automate it.

