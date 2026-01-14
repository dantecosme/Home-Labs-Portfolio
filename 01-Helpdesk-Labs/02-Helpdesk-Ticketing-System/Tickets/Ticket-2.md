### Ticket ID
- Ticket #949359
---
### User Information
- Username: mgarcia
- Department: Sales
- Authentication Method: LDAP (Lightweight Directory Access Protocol)
---
### Issue Summary
- User unable to log in to domain account
### Reported Symptoms
- User reports forgotten password
- Unable to access domain account
### Troubleshooting Steps Taken
- Accessed Active Directory Users and Computers (ADUC)
- Verified user account existed in domain
- Verified user account is enabled and unlocked

**Tools accessed:**
- Server Manager
- Active Directory Users and Computers (ADUC)
### Root Cause
- User was unable to authenticate due to forgotten domain password 
### Resolution
- Reset user password in Active Directory
- Assigned temporary password
- Enforced password change at next logon
- Instructed user to log on using temporary password
### Verification
- User confirmed successful login and password change
### Ticket Status
- Resolved