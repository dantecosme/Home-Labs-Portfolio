**Objective:**
- Create a dedicated ticketing server VM for home lab use
---
### Initial VM Configuration

- **Name:** osticket-01
- **OS:** Ubuntu Server 22.04.5 LTS
- **RAM:** 4 GB
- **CPU:** 2 cores
- **Storage:** 40 GB
- **Network Adapter:** Bridged
---
### Ubuntu Server Network Configuration

- **Interface:** enp0s3
- **Static IP:** 192.168.0.70
- **DNS:** 192.168.0.63
- **Username:** servicedesk
---
### Network Connectivity Verification

**Steps performed:**
1. Created Netplan configuration file for static IP and DNS.
2. Encountered multiple errors when applying Netplan:
    - Permissions too open
    - Error in network definition
    - Problem validating default route
    - Warning about Open vSwitch (ignored, not blocking)
3. Fixes applied:
    - Corrected file permissions (`chmod 600`)
    - Corrected YAML indentation
    - Specified correct interface (`enp0s3`)
    - Replaced deprecated `gateway4` with `routes:` for default route
4. Verified network functionality:
    - `ip addr show enp0s3` = static IP correctly assigned
    - `ping -c 4 192.168.0.63` = verified connection to Domain Controller
    - `nslookup ADDS_ServerLab.local` = verified DNS resolution      

**Outcome:**
- Server is reachable, DNS-resolvable, and ready for web services and LDAP authentication.
---
### Installing Apache, PHP, and MariaDB for osTicket

**Steps Performed:**
1. Updated the system
	- `apt update` = updates package
	- `apt upgrade` = upgrades all packages
2. Installed and verified Apache web server that will host osTicket
	- `apt install apache2` = installs and starts the Apache service 
	- `systemctl status apache2` = verified active/running
3. Installed MariaDB and enabled the service
	- `apt install mariadb-server mariadb-client`
	- `systemctl enable mariadb`
	- `systemctl start mariadb`
	- `systemctl status mariadb` = verified active/running
4. Securing MariaDB installation
	- `mysql_secure_installation` 
	- Choices during prompts:
		1. Removed anonymous users
		2. Disallowed root login remotely
		3. Removed test database
		4. Reloaded privilege tables
5. Installed PHP and required extensions
	- `apt install php php-mysql php-cli php-gd php-mbstring php-imap php-xml php-curl libapache2-mod-php`
6. Restarted Apache to load PHP

**Outcome:**
- LAMP stack installed, running, and ready to host the osTicket application.
---
### Creating the Database and User for osTicket

**Steps Performed:**
1. Logged in to MariaDB as root
2. Created dedicated database for osTicket
3. Verified database creation using `show databases;`
	- Confirmed presence of `osticket` database alongside default system databases
4. Created dedicated database user
	- Initially reused root password for application user (temporary)
	- Identified as security risk and corrected immediately after installation
5. Granted user `osticket` privileges limited to osTicket database only
	- Exited MariaDB
6. Tested database login
	- Successfully validated using `osticketuser` credentials
	- Logged out of MariaDB
7. Accessed MariaDB as root to change `osticketuser` password
	- Updated osTicket database user to unique password
	- Logging out to test new credentials
8. Re-validated database access with new credentials

**Outcome:**
- Dedicated database and least-privilege user successfully created and validated for osTicket use.
---
### Downloading and Installing osTicket

**Steps Performed:**
1. Installed supporting tools required to download and extract application files
	- unzip
	- wget
2. Attempted to download osTicket then encountered error
	- Moved to `/tmp` directory
	- Used `wget https://github.com/osTicket/osTicket/releases/latest/download/osTicket.zip`
		- Returned 404 error
	- Used `wget https://github.com/osTicket/osTicket/archive/refs/heads/develop.zip`
	- Extracted the zip file using `unzip develop.zip`
	- Moved into `osTicket-develop`
		- Could not locate `upload` folder
		- Moved back to `/tmp`
		- Removed `osTicket-develop` and `develop.zip`
3. Successfully downloaded osTicket
	- Used `wget https://github.com/osTicket/osTicket/releases/download/v1.18.1/osTicket-v1.18.1.zip`
	- Unzipped file `unzip osTicket-v1.18.1.zip`
	- Confirmed `upload` directory exists
		- `ls osTicket-v1.18.1/`
4. Moved osTicket to Apache web directory
	- osTicket files placed under Apache document root `mv upload /var/www/html/osticket`
	- Ownership assigned to Apache service account `www-data`
5. Configured osTicket settings file
	- Copied `ost-sampleconfig.php` as `ost-config.php`
	- Set permissions so the installer can write to it `chmod 0666 ost-config.php`
6. Verified Apache can serve osTicket
	- Restarted Apache service
	- Switched VMs from Ubuntu server to Windows server 2022
	- Visited osTicket web installer using Windows server's web browser
		- Noticed two recommended extensions were not installed
		- Intl Extension and APCu Extension
7. Switched VMs back to the Ubuntu server to install missing extensions
	- Installed Intl extension `php-intl`
	- Installed APCu extension `php-apcu`
	- Restarted Apache service
	-  Returned to web installer on Windows server and verified all extensions are installed
8. Configured osTicket and completed web installer
	- Service desk branding and default email configured `helpdesk@lab.local`
	- Admin account created with unique credentials
	- Installation completed successfully
	- Verified Admin login credentials
9. Secured osTicket configuration
	- Post-install hardening performed
	- Setup directory removed to prevent reinstallation
	- Configuration file secured `chmod 0644` on `ost-config.php`

**Outcome:**
- osTicket application successfully installed, secured, and accessible via web interface.
---
### Active Directory Integration

**Steps Performed:**
1. Prepared Active Directory for osTicket integration
	- Created dedicated Service Accounts OU
	- Created Service User account `svc_osticket`
	- Verified least privilege access 
	- Delegated explicit domain read permissions for LDAP authentication
		- No write or administrative permissions granted
2. Verified LDAP Ports on Ubuntu Server
	- Initial anonymous `ldapsearch` returned "bind required" error
	- Confirmed Active directory requires authenticated LDAP queries
3. Experienced DNS resolution failure during LDAP configuration
	- Unable to connect from either server to domain DNS
		- Verified Active Directory Domain Services is running
		- Verified DNS Server service is running
		- Verified Kerberos Key Distribution Center service is running
	- User error, realized I was using a placeholder domain instead of `ADDS_ServerLab.local`
	- Verified domain connectivity from both DC and osTicket server using `nslookup`
4. LDAP Authentication Plugin Installation
	- Confirmed osTicket requires the official LDAP Authentication plugin
	- Initial attempt using GitHub plugin repository failed due to version incompatibility
	- Removed incompatible plugin files and verified clean plugin directory
	- Downloaded official `auth-ldap.phar` plugin from osTicket website
	- Transferred plugin to Ubuntu server using SCP
	- Placed plugin in `/var/www/html/osticket/include/plugins/`
	- Set ownership to `www-data` and permissions for Apache
	- Successfully installed and enabled LDAP Authentication plugin via Admin Panel
5. Creating new LDAP Authentication instance
	- Name: WINSERVER2022LAB (DC's system name)
	- Status: Enabled
	- Service account used for bind: svc_osticket@ADDS_ServerLab.local
	- LDAP domain configured
6. Agent Creation and LDAP Authentication Validation
	- Attempted to create LDAP-authenticated agent using domain user
	- Encountered email validation failure due to osTicket email format restrictions
	- Resolved by updating user email attribute in Active Directory
	- Successfully created LDAP-authenticated agent
	- Verified agent login using Active Directory credentials

**Outcome:**
- osTicket successfully authenticates users against Active Directory using secure LDAP bind.
