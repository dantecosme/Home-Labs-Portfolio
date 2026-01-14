### Ticket ID
- Ticket #699131
---
### User Information
- Username: jsmith
- Department: Accounting
- Authentication Method: Lightweight Directory Access Protocol (LDAP)
---
### Issue Summary
- User is unable to log in to domain account
### Reported Symptoms
- Received "incorrect username or password" error during login
- Unable to authenticate to domain workstation
### Troubleshooting Steps Taken
- Accessed Active Directory Users and Computers (ADUC)
- Verified that user account `jsmith` was not disabled
- Identified that the account was locked due to failed authentication attempts
- Reset user password per policy
- Selected "User must change password at next logon"
- Unlocked the user account
- Instructed user to reattempt login
- User verified successful login and password update

#### Tools accessed: 
- Server Manager, 
- Active Directory Users and Computers (ADUC)
### Root Cause
- User's account was locked out due to failed login attempts
### Resolution
- Unlocked user account and ensured password reset at next logon using Active Directory Users and Computers
### Verification
- User confirmed successful login to domain workstation and access to account
### Ticket Status
- Resolved