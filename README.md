> [!IMPORTANT]
> This repository is a work in progess, started February 2026.

> [!NOTE]  
> All IP addresses, hostnames, usernames, and other identifying network information shown in this documentation are examples or sanitized values. They are not the actual values used in my home lab, but they follow the same structure and format for documentation purposes.

# 💻 Jake’s Cybersecurity & IT Networking Lab
This repository documents the design and implementation of a personal cybersecurity home lab built to gain hands-on experience with network security, virtualization, firewall configuration, and secure infrastructure design. The lab is designed to simulate an enterprise-grade network and is intentionally documented to be reproducible and educational, allowing others to follow the same process and learn from both the design decisions and lessons learned.

---

## 🚀 Get started
[**01 - Network Architecture:** Plan physical and logical network layout](<cyberlab-documentation/01 - Network Architecture.md>)

[**02 - IP Schemes:** Plan IP ranges and VLANs](<cyberlab-documentation/02 - IP Schemes.md>)

[**03 - pfSense Firewall:** Install pfSense and configure VLANs, DHCP, DNS, and firewall rules](<cyberlab-documentation/03 - pfSense Firewall.md>)

[**04 - Managed Switch:** Configure 802.1Q VLANs, trunk and access ports, and port mirroring](<cyberlab-documentation/04 - Managed Switch.md>)

[**05 - Intrusion Detection System:** Deploy Suricata and Zeek on mirrored traffic](<cyberlab-documentation/05 - Intrusion Detection System.md>)

[**06 - Kubernetes Lab Node:** Proxmox, Terraform, and Talos Linux as code](<cyberlab-documentation/06 - Kubernetes Lab Node.md>)

---

## 🎯 Objectives
- [x] Gain experience with firewall configuration and traffic control
- [ ] Practice documenting technical systems clearly and accurately
- [x] Design and implement a segmented network with VLANs
- [x] Define firewall rules following the principle of least privilege
- [x] Implement intrusion detection and preventions sytems (IDPS)
- [ ] Implement a VPN for secure remote connections over the public internet
- [ ] Set up advanced monitoring and visibility with a SIEM
- [ ] Apply security hardening across the network
- [ ] Create and experiment with offensive and defensive cybersecurity exercises 

---

## 🛠 Technologies Used

**Networking & Remote Access**
- pfSense — Firewall, routing, and network management
- VLANs — Network segmentation and isolation
- Tailscale — Secure remote access and private networking

**Virtualization & Infrastructure as Code**
- Proxmox VE — Virtualization and VM management
- Terraform — Infrastructure as code for Proxmox VMs and the Kubernetes cluster
- Talos Linux — Immutable, API-managed operating system for Kubernetes nodes

**Kubernetes Platform**
- Kubernetes — Container orchestration for the lab's cluster and services
- Cilium — CNI with kube-proxy replacement, NetworkPolicy enforcement, and host firewall
- Hubble — Network flow visibility for Cilium
- Argo CD — GitOps continuous delivery from the infrastructure repository
- Helm — Packaging and templating Kubernetes components
- CloudNativePG — PostgreSQL operator for in-cluster databases
- Local Path Provisioner — Persistent storage on each worker's data disk

**Detection & Monitoring**
- Suricata — Network intrusion detection and prevention (IDS/IPS)
- Zeek — Network security monitoring and traffic analysis
- ELK Stack — Log collection, analysis, and visualization
- Falco — Runtime security monitoring of container and node syscalls
- Prometheus & Alertmanager — Metrics collection and alerting
- Grafana — Dashboards and visualization

**Supply Chain Security & CI/CD**
- GitHub Actions — Continuous integration and release pipelines
- Docker — Minimal, distroless container images
- Trivy — Container image vulnerability scanning
- Cosign — Image signing and signed SBOM attestations
- Kyverno — Admission policies that only allow signed images

---

## 💡 Skills Demonstrated
- Network design and IP addressing
- VLAN configuration and segmentation
- Firewall rule design and validation
- Virtualization and lab orchestration
- Security-focused documentation and analysis

---


> [!WARNING]
> This lab is for educational purposes only. All vulnerable services are intentionally deployed in isolated environments.

---
