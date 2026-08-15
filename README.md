# Hi, I'm Edilberto Rodriguez 👋

## Infrastructure Engineering • Linux Systems Administration • Infrastructure as Code • Networking • Cybersecurity

I'm a Computer Systems Engineering professor and infrastructure engineer focused on designing, automating, securing, and troubleshooting production-inspired environments.

Through my home lab and technical portfolio, I build practical infrastructure projects involving **Linux systems administration, Infrastructure as Code (IaC), configuration management, networking, virtualization, automation, and defensive cybersecurity**.

My projects are built incrementally with an emphasis on understanding the underlying technologies, documenting architectural decisions, validating changes, testing failure conditions, and maintaining reproducible environments.

---

# 🚀 Current Focus

I'm currently developing an Infrastructure Engineering portfolio centered around:

* Infrastructure as Code with Terraform
* Configuration Management with Ansible and Puppet
* Linux Systems Administration
* Network Engineering
* Infrastructure Security Hardening
* Proxmox Virtualization
* VLAN Segmentation and Routing
* GitHub Actions and CI/CD
* Infrastructure Validation and Drift Detection
* Blue Team Operations
* Home Lab Automation

---

# ⭐ Featured Projects

## 🎭 Puppet Configuration Management

Centralized configuration-management environment built with **Puppet Server, Puppet Agent, Hiera, reusable modules, TLS certificate enrollment, and automated drift remediation**.

### Highlights

* Dedicated Puppet Server and Certificate Authority
* Puppet Server 8 on Ubuntu Server
* Centralized agent/server architecture
* Puppet Agent enrollment using signed TLS certificates
* Node-specific configuration with Hiera
* Reusable Puppet modules
* Package, service, user, and file management
* SSH security hardening with EPP templates
* SSH configuration validation before service refresh
* Ubuntu 24.04 socket-activated OpenSSH support
* Scheduled Puppet agent execution
* Automated configuration drift correction
* Local validation workflow
* GitHub Actions CI
* Semantic versioned development through **v1.0.0**

### Architecture

```text
                    GitHub
                       |
                       v
                puppet-homelab
                       |
                       v
              puppet-server.local
              Puppet Server / CA
                       |
              TCP 8140 / TLS
                       |
          +------------+------------+
          |                         |
          v                         v
   ubuntu-test01              ubuntu-test02
    Puppet Agent               Puppet Agent
          |                         |
          +---- Hiera Policy -------+
```

Node-specific Hiera configuration allows systems to inherit shared policy while receiving host-specific configuration.

Configuration drift was validated by deliberately modifying a Puppet-managed resource and confirming that the next Puppet run automatically restored the desired state.

**Repository**

➡️ https://github.com/edilbertorodriguez/puppet-homelab

---

## ☁️ Terraform Proxmox Infrastructure as Code

Production-inspired Infrastructure as Code project for provisioning and validating Ubuntu virtual machines on **Proxmox Virtual Environment** using Terraform, Cloud-Init, QEMU Guest Agent integration, and Ansible.

### Highlights

* Modular Terraform architecture
* Reusable Ubuntu VM module
* Multi-VM provisioning with `for_each`
* Proxmox provider integration
* Cloud-Init provisioning
* SSH key injection
* Dynamic IP discovery using QEMU Guest Agent
* Automatic Ansible inventory generation
* Terraform → Ansible deployment pipeline
* Automated post-deployment validation
* ICMP and SSH connectivity validation
* Cloud-Init completion validation
* QEMU Guest Agent validation
* Infrastructure state management
* Semantic versioned development through **v1.4.0**

### Deployment Flow

```text
Terraform
    |
    v
Proxmox VE
    |
    v
Ubuntu Virtual Machines
    |
    +--> QEMU Guest Agent IP Discovery
    |
    +--> Dynamic Ansible Inventory
    |
    v
Ansible Configuration
    |
    v
Post-Deployment Validation
```

**Repository**

➡️ https://github.com/edilbertorodriguez/terraform-proxmox-lab

---

## 🖥️ Ansible Homelab

Production-inspired configuration-management project demonstrating automated Linux administration and security configuration using Ansible.

### Highlights

* Modular Ansible role architecture
* Inventory-driven configuration management
* Linux systems administration
* Infrastructure security hardening
* SSH-based remote management
* Idempotent automation
* Configuration validation
* Git-based development workflow
* GitHub Actions CI
* Architecture documentation
* Production-oriented repository structure
* Semantic versioned release **v1.0.0**

**Repository**

➡️ https://github.com/edilbertorodriguez/ansible-homelab

---

# 🔗 Infrastructure Automation Ecosystem

These projects are designed to represent different layers of an infrastructure lifecycle:

```text
              Terraform
                  |
        Infrastructure Provisioning
                  |
                  v
              Proxmox VE
                  |
          Ubuntu Infrastructure
                  |
          +-------+-------+
          |               |
          v               v
       Ansible          Puppet
          |               |
 Initial / Ad-hoc     Continuous
 Configuration       Desired State
          |               |
          +-------+-------+
                  |
                  v
        Validation & Hardening
                  |
                  v
            GitHub Actions
```

### Terraform

Defines and provisions infrastructure.

### Ansible

Performs agentless configuration and administration over SSH.

### Puppet

Maintains centralized desired state continuously through an agent/server architecture.

### GitHub Actions

Provides automated validation and CI for infrastructure code.

---

# 🏠 Home Lab

My infrastructure lab is used to build, test, break, troubleshoot, and validate systems in an isolated environment.

## Infrastructure

* Proxmox VE
* Ubuntu Server
* Windows Server
* Raspberry Pi
* Mini PC virtualization hosts
* Cloud-Init
* QEMU Guest Agent
* GitHub Actions

## Infrastructure as Code & Automation

* Terraform
* Ansible
* Puppet
* Git
* GitHub
* Bash
* Hiera
* YAML

## Networking

* VLAN Segmentation
* Inter-VLAN Routing
* DNS
* DHCP
* VPN
* Switching
* Routing
* MikroTik
* TP-Link Omada
* UniFi

## Security & Monitoring

* Wazuh
* Security Onion
* Fail2ban
* UFW
* Linux Audit Framework (`auditd`)
* SSH Hardening
* Velociraptor
* MISP

---

# 🛠️ Technical Skills

## Linux & Systems Administration

* Ubuntu Server
* Linux CLI
* systemd
* SSH
* Package Management
* User and Group Administration
* Service Management
* Filesystem Permissions
* Troubleshooting

## Infrastructure as Code

* Terraform
* Ansible
* Puppet
* Hiera
* Cloud-Init

## Virtualization

* Proxmox VE
* Virtual Machines
* Virtual Networking
* QEMU Guest Agent

## Networking

* TCP/IP
* IPv4
* IPv6 fundamentals
* VLANs
* Trunking
* Inter-VLAN Routing
* Static Routing
* OSPF
* Spanning Tree
* EtherChannel
* ACLs
* DNS
* DHCP

## Automation & Development

* Bash
* Git
* GitHub
* GitHub Actions
* YAML
* Infrastructure validation pipelines

## Cybersecurity

* Defensive Security
* Security Monitoring
* Log Analysis
* Network Monitoring
* Linux Hardening
* SSH Hardening
* Incident Investigation
* Blue Team Operations

---

# 📜 Certifications

* ✅ **Blue Team Level 1 (BTL1)**

### Currently Developing

* Cisco CCNA networking knowledge and labs
* CompTIA Security+
* CompTIA CySA+ *(Planned)*

---

# 👨‍🏫 Teaching & Technical Leadership

Alongside my infrastructure projects, I've spent more than a decade teaching Computer Systems Engineering at the university level.

Areas I've taught include:

* Computer Networks
* Linux Administration
* Cybersecurity
* Cloud Connectivity
* Systems Administration
* Programming

I've also designed cybersecurity workshops and hands-on laboratory environments that emphasize practical troubleshooting, security monitoring, networking, and infrastructure administration.

My teaching background has strengthened my ability to:

* explain complex technical concepts clearly
* document systems and procedures
* troubleshoot methodically
* design technical labs
* mentor technical teams
* continuously learn new technologies

---

# 🎯 2026 Engineering Roadmap

### Completed

✅ Ansible configuration-management repository

✅ Terraform + Proxmox Infrastructure as Code

✅ Automated Terraform post-deployment validation

✅ Puppet configuration-management repository

✅ Centralized Puppet Server / Agent architecture

✅ Hiera node-specific configuration

✅ Infrastructure security hardening

✅ GitHub Actions CI

### In Progress / Next

🔄 CCNA networking labs and deeper network engineering

⏳ Segmented Business Network Lab

⏳ Prometheus + Grafana Monitoring Stack

⏳ Wazuh Detection Engineering Lab

⏳ Security Onion Monitoring Lab

⏳ Velociraptor DFIR Lab

⏳ Docker Infrastructure Automation

⏳ Kubernetes Homelab

---

# 💼 Professional Interests

I'm interested in opportunities involving:

* Infrastructure Engineering
* Systems Administration
* Linux Systems Engineering
* Infrastructure Automation
* DevOps
* Network Engineering
* Cybersecurity
* Blue Team Operations
* Systems Engineering
* Satellite and Mission-Critical Communications

---

# 💡 Engineering Philosophy

I believe infrastructure engineering is best learned by **designing, building, documenting, automating, breaking, troubleshooting, and validating real systems**.

My portfolio reflects that approach.

Each project begins with a small working implementation and evolves through versioned milestones that introduce additional automation, security, validation, and production-inspired architecture.

The objective is not simply to make the technology work, but to understand **why it works, how it fails, how to troubleshoot it, and how to make it reproducible**.

---

> **Always learning. Always building. Always validating.**

