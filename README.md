#  Nutanix Certified Services – Core Associate (NCS) v6

<p align="center">
  <img src="NCS.png" alt="NCS Certification Badge" width="200"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Certification-Nutanix%20NCS%20Core%20Associate-024DA1?style=for-the-badge&logo=nutanix&logoColor=white"/>
  <img src="https://img.shields.io/badge/Level-Associate-green?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Version-6.0-orange?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Status-Active-brightgreen?style=for-the-badge"/>
</p>

---

##  Table of Contents

- [About This Repository](#-about-this-repository)
- [Certification Overview](#-certification-overview)
- [Exam Details](#-exam-details)
- [Core Topics Covered](#-core-topics-covered)
- [Repository Contents](#-repository-contents)
- [How to Use This Repo](#-how-to-use-this-repo)
- [Nutanix HCI Architecture](#-nutanix-hci-architecture)
- [Key Concepts to Know](#-key-concepts-to-know)
- [Exam Tips & Strategy](#-exam-tips--strategy)
- [Official Resources](#-official-resources)
- [Certificate](#-certificate)
- [Disclaimer](#-disclaimer)

---

##  About This Repository

This repository contains **study materials, exam dumps, and certification proof** for the **Nutanix Certified Services – Core Associate (NCS-Core)** exam, Version 6.

> Whether you're a fresher entering the cloud/HCI space or an IT professional looking to validate your Nutanix skills, this repo is your one-stop study resource.

---

##  Certification Overview

The **Nutanix Certified Services – Core Associate** certification validates foundational knowledge of Nutanix products, solutions, and services. It demonstrates that the certified professional can:

- Understand the **Nutanix HCI (Hyper-Converged Infrastructure)** architecture
- Explain **Nutanix AOS (Acropolis Operating System)** features and functions
- Work with **Prism Element** and **Prism Central** management interfaces
- Perform basic **cluster operations**, administration, and troubleshooting
- Describe Nutanix **data protection** and **disaster recovery** concepts
- Understand **Nutanix licensing** models and **support services**

| Property | Details |
|----------|---------|
| **Certification Name** | Nutanix Certified Services – Core Associate |
| **Exam Code** | NCS-Core |
| **Version** | 6 |
| **Credential Type** | Associate Level |
| **Issuing Body** | Nutanix |
| **Validity** | 3 Years |
| **Delivery** | Online Proctored / Test Center |

---

##  Exam Details

| Property | Information |
|----------|-------------|
| **Number of Questions** | 75 Questions |
| **Question Types** | Multiple Choice (Single & Multiple Answer) |
| **Duration** | 90 Minutes |
| **Passing Score** | ~3000 / 5000 (approx. 60%) |
| **Language** | English |
| **Cost** | ~$199 USD |


---

##  Core Topics Covered

### 1.  Nutanix HCI Architecture
- What is Hyper-Converged Infrastructure (HCI)?
- Traditional 3-tier vs. HCI architecture comparison
- Nutanix Node, Block, and Cluster concepts
- Controller VM (CVM) – purpose and importance
- Nutanix Distributed Storage Fabric (DSF)

### 2.  Nutanix AOS (Acropolis Operating System)
- AOS features: data locality, intelligent tiering, compression, deduplication, erasure coding
- Storage pools, containers, and datastores
- Nutanix Volume Groups and iSCSI
- Hypervisor support: **AHV, VMware ESXi, Microsoft Hyper-V**

### 3.  Prism Element & Prism Central
- Prism Element – single cluster management interface
- Prism Central – multi-cluster centralized management
- Dashboard navigation, health widgets, alerts
- One-Click Operations: upgrades, expansions, remediations

### 4.  Data Protection & Disaster Recovery
- Nutanix **Snapshots** – local and remote
- **Protection Domains** – consistency groups
- **Metro Availability** – stretched clusters with zero RPO
- **Leap (Xi Leap)** – cloud-based DR
- Near-sync and Async replication policies
- RPO and RTO concepts

### 5.  Nutanix Cloud & Software Portfolio
- **Nutanix Cloud Platform (NCP)**
- **AHV** – Nutanix's native hypervisor (KVM-based)
- **Calm** – Application lifecycle management / automation
- **Flow** – Network microsegmentation and security
- **Files** – Nutanix native file services (NFS/SMB)
- **Objects** – S3-compatible object storage
- **Karbon (NKE)** – Nutanix Kubernetes Engine
- **Move** – Workload migration tool
- **Xi Cloud Services** – Hybrid/multi-cloud extensions

### 6.  Lifecycle Manager (LCM)
- Automated firmware and software upgrades
- Dark site LCM support
- Cluster upgrade best practices

### 7.  Basic Administration & Operations
- Adding a node to an existing cluster
- Expanding storage
- Managing VMs through Prism
- Creating and managing storage containers
- Monitoring cluster health and alerts
- Working with IPMI / IDRAC for hardware access

### 8.  Security & Access Control
- Role-Based Access Control (RBAC)
- Authentication: Active Directory, LDAP integration
- Data-at-rest encryption (SEDs and software)
- Audit logs and compliance

### 9.  Nutanix Licensing
- Starter, Pro, Ultimate license tiers
- AOS vs. AHV licensing
- Cloud licensing vs. on-prem licensing
- Nutanix Flex subscription model

### 10.  Nutanix Support & Services
- NUS (Nutanix Ultimate Support)
- SRE-led support model
- Nutanix Proactive Insights
- Support portal usage: **my.nutanix.com**
- NCC (Nutanix Cluster Check) – health diagnostics tool

---

##  Repository Contents

```
 Nutanix-Certified-Services---Core-Associate-6/
│
├── 📄 NCS Core Exam Dumps.pdf         ← Practice Questions & Exam Dumps
├── 🖼️  NCS.png                         ← NCS Certification Badge Image
├── 📄 NutanixCertification20260504.pdf ← Official Certificate of Completion
└── 📄 README.md                        ← This file
```

| File | Description |
|------|-------------|
| `NCS Core Exam Dumps.pdf` | A collection of practice questions, exam dumps, and model answers to help you prepare for the NCS-Core exam |
| `NCS.png` | The NCS Certification badge/logo |
| `NutanixCertification20260504.pdf` | Official Nutanix certification document issued upon passing |

---

##  How to Use This Repo

### For Exam Preparation:
1. **Clone or Download** this repository:
   ```bash
   git clone https://github.com/shivang8123/Nutanix-Certified-Services---Core-Associate-6.git
   ```

2. **Start with the Exam Dumps PDF** – Go through all questions and try to answer them before looking at the answers.

3. **Map questions to topics** – For every question you get wrong, revisit the corresponding topic from the [Core Topics](#-core-topics-covered) section above.

4. **Use official resources** – Supplement with Nutanix University courses (linked below).

5. **Practice in test conditions** – Time yourself: 75 questions in 90 minutes.

### Recommended Study Order:
```
Week 1 → HCI Architecture + AOS Fundamentals
Week 2 → Prism Element + Prism Central + Administration
Week 3 → Data Protection + Licensing + Security
Week 4 → Full Practice with Exam Dumps + Revision
```

---

##  Nutanix HCI Architecture

```
┌─────────────────────────────────────────────┐
│              Prism Central                  │  ← Multi-Cluster Management
└──────────────┬──────────────────────────────┘
               │
┌──────────────▼──────────────────────────────┐
│              Prism Element                  │  ← Single Cluster Management
└──────────────┬──────────────────────────────┘
               │
┌──────────────▼──────────────────────────────┐
│           Nutanix Cluster                   │
│  ┌────────┐  ┌────────┐  ┌────────┐         │
│  │ Node 1 │  │ Node 2 │  │ Node 3 │  ...    │
│  │  CVM   │  │  CVM   │  │  CVM   │         │
│  │  AHV   │  │  AHV   │  │  AHV   │         │
│  │ NVMe/  │  │ NVMe/  │  │ NVMe/  │         │
│  │  SSD   │  │  SSD   │  │  SSD   │         │
│  └────────┘  └────────┘  └────────┘         │
│         Distributed Storage Fabric (DSF)    │
└─────────────────────────────────────────────┘
```

---

##  Key Concepts to Know

| Concept | Quick Definition |
|---------|-----------------|
| **CVM** | Controller VM – runs Nutanix software on every node; never shut down |
| **DSF** | Distributed Storage Fabric – Nutanix's software-defined storage layer |
| **RF (Replication Factor)** | RF2 = 2 copies, RF3 = 3 copies of data across nodes |
| **Erasure Coding (EC-X)** | Space-efficient data redundancy like RAID at software level |
| **Deduplication** | Eliminates duplicate data blocks to save storage space |
| **Compression** | Reduces data size inline or post-process |
| **Tiering** | Hot data on SSD/NVMe, cold data moves to HDD automatically |
| **NCC** | Nutanix Cluster Check – CLI/GUI health check tool |
| **LCM** | Lifecycle Manager – one-click firmware & software upgrades |
| **Protection Domain** | Group of VMs with consistent DR/snapshot policies |
| **Metro Availability** | Synchronous replication between 2 sites, zero RPO |
| **Calm** | Nutanix's app automation & lifecycle management platform |
| **Flow** | Network microsegmentation for VM-level security policies |
| **Karbon/NKE** | Nutanix Kubernetes Engine – managed Kubernetes on Nutanix |

---

##  Exam Tips & Strategy

1. **Understand, don't memorize** – NCS exam tests understanding of concepts, not rote memory.
2. **Know the Nutanix stack** – Be clear on what each product (Calm, Flow, Files, Objects, Karbon) does.
3. **CVM is sacred** – Any question about "what NOT to do" usually involves not shutting down the CVM.
4. **RF2 vs RF3** – Know when to use which and the minimum node count required (RF2 = 3 nodes, RF3 = 5 nodes).
5. **Prism Element vs Central** – Know which tasks are done where.
6. **Read all options** – Many questions have multiple valid-sounding options; pick the BEST one.
7. **Time management** – ~1.2 minutes per question; skip and come back to hard ones.
8. **Practice dumps thoroughly** – The PDF in this repo is your best friend.

---

##  Official Resources

| Resource | Link |
|----------|------|
| Nutanix University | [university.nutanix.com](https://university.nutanix.com) |
| Free NCS-Core Course | [Nutanix University – NCS Core](https://university.nutanix.com/learn/course/external/view/elearning/1262/nutanix-certified-services-ncs-core) |
| Nutanix Support Portal | [my.nutanix.com](https://my.nutanix.com) |
| Nutanix Documentation | [portal.nutanix.com/page/documents](https://portal.nutanix.com/page/documents) |
| Nutanix Community | [community.nutanix.com](https://community.nutanix.com) |



---

##  Certificate

>  **Successfully cleared the Nutanix Certified Services – Core Associate v6 exam!**

The official certificate is included in this repository:
 **`NutanixCertification20260504.pdf`**

<p align="center">
  <img src="NCS.png" alt="NCS Badge" width="150"/>
  <br>
  <i>Issued by Nutanix | Valid for 3 Years</i>
</p>

---

##  Disclaimer

> The exam dumps and study materials in this repository are shared **for educational purposes only**. They are intended to help learners understand the concepts and format of the NCS-Core exam.
>
> - Do **not** use dumps as a substitute for genuine learning.
> - Nutanix certifications hold value only when backed by real understanding.
> - Always respect the **Nutanix Certification NDA** and exam integrity policies.
> - This repository is **not affiliated with or endorsed by Nutanix, Inc.**

---

## 👤 Author

**Shivang** – [@shivang8123](https://github.com/shivang8123)

> *"Certifications are not the destination — they are milestones on the journey of mastery."*

---

<p align="center">
  ⭐ <b>If this repository helped you, please give it a star!</b> ⭐
  <br><br>
  <a href="https://github.com/shivang8123/Nutanix-Certified-Services---Core-Associate-6/stargazers">
    <img src="https://img.shields.io/github/stars/shivang8123/Nutanix-Certified-Services---Core-Associate-6?style=social"/>
  </a>
</p>
