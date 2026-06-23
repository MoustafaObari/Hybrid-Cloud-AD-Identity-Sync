<a id="top"></a>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=180&color=0:0078D4,100:5E5CE6&text=Hybrid%20Cloud%20AD%20Identity%20Sync&fontAlignY=35&fontColor=ffffff&fontSize=34&desc=Active%20Directory%20to%20Microsoft%20Entra%20ID%20with%20Cloud%20Sync&descAlignY=58&descSize=13" alt="Hybrid Cloud AD Identity Sync Banner" />
</p>

<h1 align="center">Hybrid Cloud Identity Sync with Active Directory and Microsoft Entra ID</h1>

<p align="center">
  <a href="https://github.com/MoustafaObari/Hybrid-Cloud-AD-Identity-Sync">
    <img src="https://img.shields.io/badge/View_on_GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="View on GitHub">
  </a>
</p>

<p align="center">
  <b>A screenshot-based hybrid identity proof-of-connection lab showing on-premises Active Directory connected to Microsoft Entra ID using Microsoft Entra Cloud Sync and the Microsoft Entra Provisioning Agent.</b>
</p>

<p align="center">
  <a href="#overview"><img src="https://img.shields.io/badge/Overview-111827?style=for-the-badge" alt="Overview" /></a>
  <a href="#architecture"><img src="https://img.shields.io/badge/Architecture-111827?style=for-the-badge" alt="Architecture" /></a>
  <a href="#proof-summary"><img src="https://img.shields.io/badge/Proof%20Summary-111827?style=for-the-badge" alt="Proof Summary" /></a>
  <a href="#use-cases"><img src="https://img.shields.io/badge/Use%20Cases-111827?style=for-the-badge" alt="Use Cases" /></a>
  <a href="#workflow"><img src="https://img.shields.io/badge/Workflow-111827?style=for-the-badge" alt="Workflow" /></a>
  <a href="#screenshots"><img src="https://img.shields.io/badge/Screenshots-111827?style=for-the-badge" alt="Screenshots" /></a>
  <a href="#security-design"><img src="https://img.shields.io/badge/Scope%20Control-111827?style=for-the-badge" alt="Scope Control" /></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Windows%20Server-2022-0078D4?style=flat-square&logo=windows&logoColor=white" alt="Windows Server" />
  <img src="https://img.shields.io/badge/Active%20Directory-Domain%20Services-111827?style=flat-square&logo=microsoft&logoColor=white" alt="Active Directory" />
  <img src="https://img.shields.io/badge/Microsoft%20Entra%20ID-5E5CE6?style=flat-square&logo=microsoftazure&logoColor=white" alt="Microsoft Entra ID" />
  <img src="https://img.shields.io/badge/Cloud%20Sync-16A34A?style=flat-square&logo=microsoft&logoColor=white" alt="Cloud Sync" />
  <img src="https://img.shields.io/badge/Provisioning%20Agent-2563EB?style=flat-square&logo=microsoft&logoColor=white" alt="Provisioning Agent" />
  <img src="https://img.shields.io/badge/Screenshot%20Evidence-0F172A?style=flat-square" alt="Screenshot Evidence" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-1.0.0-111827?style=flat-square" alt="Version" />
  <img src="https://img.shields.io/badge/Status-Completed-16A34A?style=flat-square" alt="Status" />
  <img src="https://img.shields.io/badge/Focus-Hybrid%20Identity%20%7C%20IT%20Support-2563EB?style=flat-square" alt="Focus" />
  <img src="https://img.shields.io/badge/License-MIT-16A34A?style=flat-square" alt="License" />
</p>

---

<a id="overview"></a>

## 🌸 Overview

**Hybrid Cloud Identity Sync with Active Directory and Microsoft Entra ID** is a simple, professional demo project built around a common identity support scenario: connecting an on-premises Active Directory environment to Microsoft Entra ID using **Microsoft Entra Cloud Sync**.

This is intentionally a **proof-of-connection project**. It is not an automation repo, not a video walkthrough, and not a production migration plan. The goal is to show that the core hybrid identity pieces were configured, scoped, validated, and documented clearly.

This lab answers one practical question:

> Can an on-premises Active Directory environment be prepared, connected, scoped, and validated for cloud identity synchronization with Microsoft Entra ID?

The screenshots prove the answer is **yes**: the local AD environment exists, the provisioning agent was configured, server-side services were running, LDAP and Global Catalog connectivity were validated, Cloud Sync was enabled, sync health was reviewed, and selected OU scoping was documented.

| Component | Lab Value |
|---|---|
| Domain Controller | `DC-01` |
| Lab Domain | `Moustafa.Lab.Local` |
| Cloud Tenant | `MO's Demo LAB` |
| Sync Method | Microsoft Entra Cloud Sync |
| Agent | Microsoft Entra Provisioning Agent |
| Scope Model | Selected OU scoping |
| Evidence Type | Screenshots and documentation |

---

<a id="architecture"></a>

## 🧭 Architecture

<p align="center">
  <img src="assets/hybrid-identity-architecture.svg" alt="Hybrid identity architecture diagram" width="100%" />
</p>

```text
On-Premises Active Directory
        │
        ▼
Microsoft Entra Provisioning Agent
        │
        ▼
Microsoft Entra Cloud Sync
        │
        ▼
Microsoft Entra ID
```

| Layer | Purpose |
|---|---|
| **Active Directory** | Acts as the on-premises identity source for the lab. |
| **Provisioning Agent** | Bridges the local AD environment to Microsoft Entra Cloud Sync. |
| **Cloud Sync Configuration** | Defines what is synchronized and confirms service health. |
| **Selected OU Scoping** | Limits the lab sync scope to a controlled set of objects. |
| **Microsoft Entra ID** | Represents the cloud identity destination and Microsoft 365 readiness layer. |

---

<a id="proof-summary"></a>

## ✅ Proof Summary

| Proof Area | What Was Captured | Why It Matters |
|---|---|---|
| **On-premises identity source** | Windows Server domain controller and ADUC OU structure. | Shows there is a real local identity source, not only a cloud-only tenant. |
| **Scoped users** | Departmental users visible inside a selected OU. | Shows the objects that can be used for controlled sync testing. |
| **Provisioning agent setup** | Microsoft Entra Provisioning Agent configuration completed successfully. | Shows the agent was installed and registered for the tenant connection. |
| **Agent readiness** | Provisioning-related services installed and running. | Shows the server-side component is active and support-checkable. |
| **Directory connectivity** | LDAP and Global Catalog reachability validated from the server. | Shows the server can reach the local directory services required for identity work. |
| **Cloud-side configuration** | Microsoft Entra Connect / Cloud Sync area enabled in the tenant. | Shows the Microsoft cloud side is prepared for hybrid identity synchronization. |
| **Sync configuration** | AD to Microsoft Entra ID Cloud Sync configuration captured. | Shows the sync relationship was created and visible. |
| **Health validation** | Cloud Sync status shown as healthy/successful. | Shows the configuration reached a successful operational state. |
| **Scope control** | Selected OU scoping filters documented. | Shows the lab used controlled sync targeting instead of broad synchronization. |

---

<a id="use-cases"></a>

## 💼 Use Cases

| Use Case | What This Project Demonstrates |
|---|---|
| **IT Support / Help Desk** | Understand where synced cloud identities come from and what to check when identity issues occur. |
| **Desktop / Systems Support** | Validate domain controller context, agent services, and directory connectivity. |
| **Microsoft 365 Administration** | Connect on-premises identity infrastructure to Microsoft Entra ID for cloud identity visibility. |
| **Identity & Access Support** | Review source-of-authority design, OU scoping, and synchronization health. |
| **Hybrid Cloud Operations** | Demonstrate the bridge between Active Directory and Microsoft cloud identity services. |
| **Documentation & Handoff** | Capture screenshots, implementation notes, scope decisions, and troubleshooting references. |

---

<a id="features"></a>

## ✨ Features

- ✅ Windows Server domain controller used as the on-premises identity source.
- ✅ Active Directory OU structure documented with departmental users.
- ✅ Microsoft Entra Provisioning Agent installed and configured.
- ✅ Provisioning agent services shown running on the server.
- ✅ LDAP and Global Catalog reachability validated.
- ✅ Microsoft Entra Connect / Cloud Sync area shown in the tenant.
- ✅ Cloud Sync configuration overview captured.
- ✅ Cloud Sync health shown as healthy/successful.
- ✅ Selected OU scoping filters documented.
- ✅ Screenshot evidence organized for GitHub.
- ✅ No scripts or video required; the project is intentionally documentation and proof focused.

---

<a id="tech-stack"></a>

## 🧰 Tech Stack

| Layer | Technology |
|---|---|
| Server Platform | Windows Server |
| Directory Service | Active Directory Domain Services |
| Domain Controller | `DC-01` |
| Lab Domain | `Moustafa.Lab.Local` |
| Cloud Identity | Microsoft Entra ID |
| Hybrid Sync | Microsoft Entra Cloud Sync |
| Agent Component | Microsoft Entra Provisioning Agent |
| Validation Evidence | Services, LDAP, Global Catalog, Cloud Sync health |
| Documentation | Markdown, screenshots, and architecture diagram |

---

<a id="workflow"></a>

## 🏗️ Hybrid Identity Workflow

```text
On-Premises Active Directory
└── Moustafa.Lab.Local
    └── Company OU structure
        ├── HR users
        ├── Departmental OUs
        └── Scoped identity objects
                │
                ▼
Windows Server / DC-01
├── Microsoft Entra Provisioning Agent installed
├── Agent configuration completed
├── Agent services running
└── LDAP / Global Catalog connectivity validated
                │
                ▼
Microsoft Entra Cloud Sync
├── AD to Microsoft Entra ID configuration created
├── Selected OU scoping applied
├── Cloud Sync health reviewed
└── Configuration status validated
                │
                ▼
Microsoft Entra ID
└── Hybrid identity foundation documented for Microsoft 365 readiness
```

| Phase | Purpose |
|---|---|
| **AD Foundation** | Confirm the domain controller and organize users with OUs. |
| **Agent Setup** | Install and configure the Microsoft Entra Provisioning Agent. |
| **Service Validation** | Confirm provisioning-related services are installed and running. |
| **Connectivity Validation** | Validate LDAP and Global Catalog reachability from the server. |
| **Cloud Sync Setup** | Create the AD to Microsoft Entra ID Cloud Sync configuration. |
| **Scope Control** | Limit synchronization to selected OUs for a controlled pilot model. |
| **Health Review** | Confirm healthy Cloud Sync status from the Microsoft Entra admin center. |
| **Documentation** | Capture evidence for GitHub, portfolio review, and interview discussion. |

---

## 🧪 Support Validation Checklist

| Check | Evidence Location | Support Value |
|---|---|---|
| Domain controller/admin context confirmed | Screenshot 1 | Confirms work was performed from the AD server context. |
| OU structure reviewed | Screenshot 2 | Confirms identity objects are organized before synchronization. |
| Pilot users visible in scoped OU | Screenshot 3 | Confirms candidate objects exist for scoped sync. |
| Provisioning agent configured | Screenshot 4 | Confirms agent registration path completed. |
| Agent installed on server | Screenshot 5 | Confirms required agent component exists locally. |
| Agent services running | Screenshot 6 | Confirms server-side sync services can be checked during support. |
| LDAP / Global Catalog reachable | Screenshot 7 | Confirms basic directory connectivity. |
| Cloud Sync area available | Screenshot 8 | Confirms tenant-side hybrid identity area is enabled. |
| Sync configuration visible | Screenshot 9 | Confirms AD-to-Entra configuration exists. |
| Health status reviewed | Screenshot 10 | Confirms operational status was validated. |
| Scope filters documented | Screenshot 11 | Confirms controlled OU-based sync scope. |

---

<a id="repository-structure"></a>

## 📁 Repository Structure

```text
Hybrid-Cloud-AD-Identity-Sync/
│
├── README.md
├── LICENSE
├── .gitignore
│
├── assets/
│   └── hybrid-identity-architecture.svg
│
├── docs/
│   ├── Architecture-and-Scope.md
│   ├── Implementation-Steps.md
│   ├── Screenshot-Checklist.md
│   ├── Support-Validation-Checklist.md
│   ├── Troubleshooting-Notes.md
│   └── Resume-Bullets.md
│
└── screenshots/
    ├── server-ad/
    ├── provisioning-agent/
    ├── validation/
    └── cloud-sync/
```

> This repository does not include scripts or a demo video. It is designed as a clean screenshot-based proof that the hybrid identity connection was configured and validated.

---

<a id="screenshots"></a>

## 🖼️ Screenshots

### On-Premises Active Directory

| Domain Controller Session | ADUC OU Structure | HR OU Users |
|---|---|---|
| <img src="screenshots/server-ad/01-domain-controller-admin-session.png" width="100%" /> | <img src="screenshots/server-ad/02-active-directory-ou-structure.png" width="100%" /> | <img src="screenshots/server-ad/03-hr-ou-users-visible.png" width="100%" /> |

### Microsoft Entra Provisioning Agent

| Agent Configuration Complete | Agent Software Installed | Agent Services Running |
|---|---|---|
| <img src="screenshots/provisioning-agent/04-provisioning-agent-configuration-complete.png" width="100%" /> | <img src="screenshots/provisioning-agent/05-provisioning-agent-software-installed.png" width="100%" /> | <img src="screenshots/provisioning-agent/06-provisioning-agent-services-running.png" width="100%" /> |

### Validation Evidence

| LDAP and Global Catalog Reachability |
|---|
| <img src="screenshots/validation/07-ldap-global-catalog-reachability-tests.png" width="100%" /> |

### Microsoft Entra Cloud Sync

| Microsoft Entra Connect Enabled | Cloud Sync Configuration Overview |
|---|---|
| <img src="screenshots/cloud-sync/08-microsoft-entra-connect-enabled.png" width="100%" /> | <img src="screenshots/cloud-sync/09-cloud-sync-configuration-overview.png" width="100%" /> |

| Cloud Sync Healthy Status | Cloud Sync Scoping Filters |
|---|---|
| <img src="screenshots/cloud-sync/10-cloud-sync-healthy-status.png" width="100%" /> | <img src="screenshots/cloud-sync/11-cloud-sync-scoping-filters.png" width="100%" /> |

---

## 📘 Screenshot Descriptions

| # | Screenshot | Description |
|---:|---|---|
| 1 | Domain Controller Session | Shows the Windows Server domain controller/admin context used for the lab. |
| 2 | ADUC OU Structure | Shows the local Active Directory organizational unit structure. |
| 3 | HR OU Users | Shows departmental users inside a scoped OU. |
| 4 | Agent Configuration Complete | Shows the Microsoft Entra Provisioning Agent configuration completed successfully. |
| 5 | Agent Software Installed | Shows the provisioning agent software installed on the server. |
| 6 | Agent Services Running | Shows provisioning-related services running from PowerShell. |
| 7 | LDAP / Global Catalog Tests | Shows LDAP and Global Catalog reachability checks from the server. |
| 8 | Microsoft Entra Connect Enabled | Shows the Microsoft Entra Connect area enabled in the tenant. |
| 9 | Cloud Sync Configuration Overview | Shows the AD to Microsoft Entra ID Cloud Sync configuration overview. |
| 10 | Cloud Sync Healthy Status | Shows Cloud Sync health/status as successful. |
| 11 | Cloud Sync Scoping Filters | Shows selected OU scoping filters used for controlled synchronization. |

---

<a id="security-design"></a>

## 🔐 Security Design and Scope Control

### Why this project uses selected OU scoping

This lab uses selected OU scoping instead of synchronizing the full directory. In real hybrid identity work, a safer rollout usually starts with a controlled group of users or OUs before expanding synchronization more broadly.

The safer design was:

- ✅ Keep the lab domain isolated from production.
- ✅ Use selected OU scoping instead of syncing the full directory.
- ✅ Validate the provisioning agent before relying on Cloud Sync results.
- ✅ Confirm LDAP and Global Catalog reachability from the server.
- ✅ Review Cloud Sync health from the Microsoft Entra admin center.
- ✅ Document screenshots as evidence instead of overbuilding fake enterprise complexity.

### What this project proves

- The local AD environment was prepared and organized.
- The Microsoft Entra Provisioning Agent was configured.
- Agent-related services were installed and running.
- LDAP and Global Catalog connectivity were validated.
- Microsoft Entra Cloud Sync configuration and health were reviewed.
- OU scoping was used to control synchronization scope.

### What this project does not claim

- It does not claim to be a production migration.
- It does not claim to be a full enterprise identity governance implementation.
- It does not include automation scripts.
- It does not include a demo video.
- It does not expose production data or credentials.

### Data handling note

The screenshots are from a lab environment. No real company identity data, production credentials, secrets, certificates, recovery keys, or private keys are included.

---

## 🧠 What I Learned

This project strengthened my understanding of:

- Active Directory as an on-premises identity source.
- Microsoft Entra ID as a cloud identity platform.
- Microsoft Entra Cloud Sync setup and health review.
- Microsoft Entra Provisioning Agent installation and validation.
- OU-based scoping for safer hybrid identity rollout.
- LDAP and Global Catalog connectivity checks.
- How hybrid identity supports Microsoft 365 readiness.
- Clear documentation practices for IT support and identity projects.

---

<a id="resume-summary"></a>

## 🧾 Resume Summary Version

Built a hybrid identity proof-of-connection lab connecting on-premises Active Directory to Microsoft Entra ID using Microsoft Entra Cloud Sync and the Microsoft Entra Provisioning Agent. Documented the domain controller, AD OU structure, provisioning agent configuration, agent services, LDAP and Global Catalog connectivity checks, Cloud Sync health, and selected OU scoping evidence through a professional GitHub repository.

---

## 🎯 Skills Demonstrated

| Category | Skills |
|---|---|
| Active Directory | Domain controller context, OU structure, user objects, scoped identity source |
| Microsoft Entra ID | Cloud identity integration, tenant-side sync visibility, hybrid identity readiness |
| Microsoft Entra Cloud Sync | AD to Entra ID configuration, health review, selected OU scoping |
| Provisioning Agent | Installation, registration, service validation, server-side readiness checks |
| Windows Server | Server administration, services review, directory connectivity validation |
| Identity Support | Source-of-authority awareness, sync scope review, hybrid troubleshooting basics |
| Documentation | Screenshots, README, architecture diagram, implementation notes, troubleshooting notes, resume bullets |

---

## 🧩 Optional Future Enhancements

- Add cloud-side synced user screenshots after a future lab run.
- Add a clean comparison note between Microsoft Entra Cloud Sync and classic Connect Sync.
- Add a short demo video only if there is a future end-to-end rerun.

---

<a id="developer"></a>

## 👨‍💻 Developer

**Moustafa Obari**  
IT Support Specialist • Microsoft 365 • Entra ID • Intune • Active Directory  
📍 Toronto, Canada

- 🔗 [GitHub](https://github.com/MoustafaObari)
- 🔗 [LinkedIn](https://www.linkedin.com/in/moustafaobari)
- ✉️ moustafaobari@gmail.com

---

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=MoustafaObari&label=Profile%20Views&color=0078D4&style=flat-square" alt="Profile Views Counter"/>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=110&section=footer&color=0:5E5CE6,100:0078D4&text=Connecting%20on-premises%20identity%20to%20cloud%20identity%20with%20clear%20evidence%20and%20controlled%20scope.&fontColor=ffffff&fontSize=13&fontAlignY=70" alt="Footer" />
</p>

<p align="center">
  © 2026 Moustafa Obari — crafted with 💙 Active Directory, Microsoft Entra ID, Cloud Sync, Markdown, and strong coffee.
</p>

<p align="center">
  <a href="#top">⬆ Back to Top</a>
</p>
