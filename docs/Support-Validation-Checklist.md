# Support Validation Checklist

This checklist explains how the screenshot evidence maps to a practical hybrid identity support review.

| Step | Validation Point | Evidence |
|---:|---|---|
| 1 | Confirm the server/admin context. | Domain controller session screenshot. |
| 2 | Review the local AD structure. | ADUC OU structure screenshot. |
| 3 | Confirm scoped pilot users exist. | HR OU users screenshot. |
| 4 | Confirm the provisioning agent completed configuration. | Agent configuration complete screenshot. |
| 5 | Confirm the agent software is installed. | Agent software installed screenshot. |
| 6 | Confirm provisioning-related services are running. | Agent services running screenshot. |
| 7 | Confirm LDAP and Global Catalog reachability. | LDAP / Global Catalog validation screenshot. |
| 8 | Confirm the tenant-side Cloud Sync area is available. | Microsoft Entra Connect enabled screenshot. |
| 9 | Confirm the AD-to-Entra Cloud Sync configuration exists. | Cloud Sync configuration overview screenshot. |
| 10 | Confirm Cloud Sync health is successful. | Cloud Sync healthy status screenshot. |
| 11 | Confirm synchronization scope is controlled. | Cloud Sync scoping filters screenshot. |

## Support mindset

The purpose of this lab is not to show a large migration. It is to prove that the identity path is understandable and supportable:

```text
Local AD object → Provisioning Agent → Cloud Sync configuration → Microsoft Entra ID readiness
```

A support technician should be able to use these screenshots to explain what was connected, what was validated, and where to start troubleshooting if synchronization fails.
