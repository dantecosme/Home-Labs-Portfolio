### Ticket ID
- Ticket #111104
---
### User Information
- Username: rthomas
- Department: HR
- Authentication Method: LDAP (Lightweight Directory Access Protocol)
---
### Issue Summary
- User unable to install required software on workstation
### Reported Symptoms
- Received error indicating insufficient permissions during software installation
### Troubleshooting Steps Taken
- Reviewed local user group membership on affected workstation
- Verified user is not a member of the local Administrators group

**Tools accessed:** 
- Local Users and Groups (lusrmgr.msc)
- User Account Control (UAC)
### Root Cause
- Software installation failed due to insufficient local administrative privileges
### Resolution
- Installed required software using administrative credentials without granting persistent elevated privileges
### Verification
- User confirmed software installer ran without errors, software launches successfully, and is functional
### Ticket Status
- Resolved