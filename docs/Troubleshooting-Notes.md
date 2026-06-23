# Troubleshooting Notes

## Provisioning agent does not appear healthy

Check:

- Provisioning-related Windows services.
- Server internet access.
- Tenant registration status.
- Admin permissions used during registration.
- Time sync and DNS resolution.

## LDAP or Global Catalog tests fail

Check:

- Domain controller service health.
- DNS configuration.
- Firewall rules.
- AD DS service status.
- Domain name spelling.

## Users do not sync as expected

Check:

- OU scoping filters.
- Whether the user object is inside the scoped OU.
- Cloud Sync configuration status.
- Agent health.
- Attribute requirements and validation errors.

## Good support workflow

1. Validate server health first.
2. Validate agent services.
3. Validate directory connectivity.
4. Review Cloud Sync health.
5. Review scoping filters.
6. Confirm expected objects are inside the scoped OU.

## What to document during handoff

- Which domain and OU were used.
- Which server hosts the provisioning agent.
- Whether agent services are running.
- Whether LDAP and Global Catalog checks pass.
- Whether Cloud Sync health is successful.
- Which OU filters are in scope.
