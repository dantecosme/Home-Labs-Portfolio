### Ticket ID
- Ticket #503700
---
### User Information
- Username: rthomas
- Department: HR
- Authentication Method: LDAP (Lightweight Directory Access Protocol)
---
### Issue Summary
- User unable to access department shared network drive
### Reported Symptoms
- Unable to access HR share drive
- Public share drive is visible
### Troubleshooting Steps Taken
- Accessed Active Directory Users and Computers (ADUC)
- Reviewed user security group membership associated with drive mapping
- Identified user was not a member of required drive-mapping security group

 **Tools accessed:**
 - Server manager
 - Active Directory Users and Computers
### Root Cause
- User lacked required security group membership for shared network drive
### Resolution
- Added user back to correct security group "HR Team"
- Instructed user to log off and back on to enforce changes
### Verification
- User confirmed HR share drive was now accessible
### Ticket Status
- Resolved