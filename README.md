# Edilberto Rodriguez

**I want to enable communications through space.**

I’m drawn to the ground side of satellite communications. When a remote site loses its primary connection, how quickly can the backup path carry traffic? Can the operator tell what happened? Can they still reach the Linux systems they need to fix it?

Those questions guide my work in networking, cybersecurity and infrastructure. I’ve spent more than a decade teaching computer systems engineering. These days I also build labs where I can test an idea, measure the result and share what I learned.

[Portfolio](https://www.edilbertorodriguez.com/) · [Networking labs](https://github.com/edilbertorodriguez/networking-labs) · [Security automation](https://github.com/edilbertorodriguez/security-automation)

## What happens when the ground station loses a router?

In [a simulated dual-ISP ground station](https://github.com/edilbertorodriguez/networking-labs/tree/main/dual-isp-resilience), I stopped the primary edge router and watched HTTP probes from a Linux client. At one stage the gateway recovered about three seconds before the application. That gap led me to investigate BGP next-hop tracking.

After tuning BFD, HSRP and BGP, the measured HTTP interruption fell from **43.694 seconds to 3.016 seconds** on average across three optimized trials. All three finished under five seconds.

[See the failover timeline and routing evidence](https://github.com/edilbertorodriguez/networking-labs/tree/main/dual-isp-resilience#failover-timeline)

## Systems I build and defend

| Area | Work you can explore |
| --- | --- |
| Linux security | [Bash and Python tools](https://github.com/edilbertorodriguez/security-automation) for SSH troubleshooting, TLS certificate checks and service health |
| Cybersecurity operations | [SOC investigations](https://github.com/edilbertorodriguez/soc-investigation-portfolio) and a lab for correlating endpoint and network evidence |
| Infrastructure automation | [Terraform on Proxmox](https://github.com/edilbertorodriguez/terraform-proxmox-lab) for repeatable VM deployments and [Ansible](https://github.com/edilbertorodriguez/ansible-homelab) for host configuration |
| Satellite connectivity | [TerraTech](https://www.edilbertorodriguez.com/#projects), a design for collecting agricultural sensor data at the edge and relaying it over Starlink |

## What I’m studying

- **Cisco CCNA** — routing, switching and troubleshooting the path from a client to an application.
- **NVIDIA AI Infrastructure and Operations** — how GPU systems, networking and storage work together to support AI workloads.

I’ve earned **Blue Team Level 1 (BTL1)** and the **Google Cybersecurity Certificate**.

I’m especially interested in network operations and Linux infrastructure roles supporting satellite ground systems and remote sites.
