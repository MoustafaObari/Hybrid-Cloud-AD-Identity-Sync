# Implementation Steps

This repository is a screenshot-based demo proof. It focuses on configuration evidence and validation, not automation.

## 1. Prepare Active Directory

- Confirm the Windows Server domain controller is available.
- Open Active Directory Users and Computers.
- Validate the company OU structure.
- Confirm departmental users exist inside scoped OUs.

## 2. Install the Provisioning Agent

- Install the Microsoft Entra Provisioning Agent.
- Sign in to the Microsoft Entra tenant during setup.
- Register the agent successfully.
- Confirm provisioning-related services are installed and running.

## 3. Configure Microsoft Entra Cloud Sync

- Open the Microsoft Entra admin center.
- Navigate to the Microsoft Entra Connect / Cloud Sync area.
- Create an AD to Microsoft Entra ID configuration.
- Apply selected OU scoping.
- Review the Cloud Sync configuration overview and health status.

## 4. Validate the Connection

- Confirm the server/admin context.
- Confirm provisioning-related services are running.
- Validate LDAP and Global Catalog reachability.
- Capture both server-side and cloud-side evidence.

## 5. Document the Proof

- Organize screenshots by project phase.
- Write support-focused notes.
- Explain scope decisions clearly.
- Avoid overclaiming production scale.

## Final result

The final repo proves a controlled hybrid identity path from Active Directory to Microsoft Entra ID using Microsoft Entra Cloud Sync. No scripts or video are required for this project because the value is in the configuration evidence and validation screenshots.
