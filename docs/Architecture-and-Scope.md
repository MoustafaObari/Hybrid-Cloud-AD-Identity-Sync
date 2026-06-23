# Architecture and Scope

## Purpose

This project is a screenshot-based proof-of-connection lab. It demonstrates that an on-premises Active Directory environment can be connected to Microsoft Entra ID using Microsoft Entra Cloud Sync and the Microsoft Entra Provisioning Agent.

## Architecture

![Hybrid identity architecture](../assets/hybrid-identity-architecture.svg)

```text
Active Directory Domain Services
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

## Lab Environment

| Component | Value |
|---|---|
| Domain Controller | DC-01 |
| Server OS | Windows Server |
| Domain | Moustafa.Lab.Local |
| Cloud Tenant | MO's Demo LAB |
| Sync Method | Microsoft Entra Cloud Sync |
| Agent | Microsoft Entra Provisioning Agent |
| Scope Model | Selected OU scoping |

## Scope Control

This project intentionally uses a controlled OU sync scope instead of syncing the full directory. This models a safer pilot rollout pattern and avoids pretending that the lab is a large production environment.

## Out of Scope

- Production migration planning
- Full enterprise rollout
- Automated provisioning scripts
- Demo video production
- Identity governance or privileged access management

## Evidence model

This project uses screenshots, written implementation notes, and a visual architecture diagram as evidence. It is meant to be reviewed as a configuration proof, not as a runnable automation repository.
