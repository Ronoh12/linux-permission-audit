# Linux Permission Security Audit – Notes

## Current User Context
- Username: saay
- Groups: saay adm cdrom sudo dip plugdev users

## Test Users
Created audituser and testuser for permission testing.

## Permission Findings
- secure.txt uses restrictive permissions (600)
- insecure.txt is world-readable and writable (777)

## System Permission Risks
- World-writable files increase tampering risk
- SUID binaries allow privilege escalation if vulnerable
## Security Assessment
Improper file permissions can allow unauthorized users to modify system files or escalate privileges.

World-writable files and SUID binaries represent elevated risk and should be reviewed regularly.

## Recommendations
- Apply least privilege permissions
- Remove unnecessary write access
- Monitor SUID binaries

