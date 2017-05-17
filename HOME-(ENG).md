#ACTIVE DIRECTORY BASIC CONCEPTS

## What is Active Directory?
Microsoft has developed the Active Directory system as a new directory system with Windows 2000 that comes after Windows NT. Active Directory® is a service that stores information about objects on the network and does not use this information for users, network management, and security. The Active Array itself contains many elements such as users, groups and configuration information.

The basic objects held on the Active Directory are as follows:

* Users (user accounts)
* Groups (managers, operators, user groups, etc.)
* Computers
* printers
* servers
* Domains
* sites

## What does Active Directory provide?

We mentioned that Active Directory is a management system used for network management and manages the resources on the network. For example, in the company network; Such as defining users who will have access to a file (with permissions). In addition to permissions, the key thing in Active Directory is authentication. The authentication system allows only authorized users to use the network in order to restrict access and configuration operations on a user-by-user basis.

Let's list Active Directory as follows:

* Allows the network to be organized into domains (domains) called domains.
* Keeps a list of users and groups centrally.
* Provides authentication: Allows users and groups to access resources only if they have the necessary permissions.
* Allows objects in the domain to be searched through many features.
* Allows the domain to be divided into subparts called OUs. These smaller units enable the management to be delegated.
* Central management
* Scalability
* Integration with DNS
* Policy-based management
* Multi-master replication
* Flexible authentication and authorization
* Can work with other directory services
* Signed and encrypted LDAP traffic
* Management with scripts


Active directory can be thought of as a database. Active directory provides a single point of administration. Allows users to access directory resources with a single session.


## Active Directory Properties

Active Directory has certain features:

** Central Data Storage: ** In Active Directory, all data contained in the system is stored in a single database. (NTDS.DIT). With a centralized database, users can easily access the objects they want.

** Scalability: ** Active Directory has the scalability ability to meet different network requirements. Domain, OU and tree structures can be applied to small, medium and large-scale enterprise networks.

** Extensibility: ** The structure of the Active Directory database is expandable. Additional features can be added to the database that has a particular schema.

** Hierarchical: ** The domain structure is hierarchical. It also supports a hierarchical naming system. Domain names such as DNS domain names are provided by the Internet model. Like Fc-holding.com, izmir.fc-holding.com.

** Manageability: ** Active Directory domains can be managed by the system administrator with many tools. These operations can be done in one place and with a single sign on.

** Integration with Domain Name System (DNS): ** Active Directory integrates with DNS, a standard Internet (TCP / IP) service. Both use the same hierarchical naming conventions. DNS is an important service, especially in naming (resolving names) and finding servers through the server records it contains.
Policy-based management: Central policies that restrict the operations of users and computers in a site, domain, or OU can be organized. This ensures that only authorized processes and computer settings are made available to users.

** Replication of information: ** It has advanced replication technology to provide continuity, fault tolerance and load balancing of Active Directory information. On this count, domain objects (data) are copied between domain controller computers.

** The Active Directory system is based on certain technologies: **

** Flexible and secure authentication (authorization): ** Active Directory uses many authentication protocols. Kerberos v5, SSL v3 and TLS v3 certifications are some of these.

** Security integration: ** Active Directory integrates with Windows Server 2012 security. Access to each object in the array can be controlled.

** Can work with other directory services: ** Built on Active Directory LDAP v3 and NSPI. It can interoperate with other directory services using these protocols.
Signed and encrypted LDAP traffic: By default, all LDAP traffic is digitally signed and encrypted.

** Access from one point: ** "Single Sing On". Access to the entire network with a single logon. It means that the Administrator will manage the entire network with a logon operation from one place.

** Delegation: ** OUs allow some of the administrative operations (password change, user creation day-to-day operations) to be transferred to an authorized user in the local units (OU).


## Active Directory Supported Technologies

The purpose of Active Directory is to provide a standard system management (network management). For this purpose, there are certain standards in Active Directory design.
The technologies that Active Directory supports are:

** DHCP **

The Dynamic Host Configuration Protocol (DHCP) service allows IP addresses to be distributed centrally. The DHCP service, along with DNS (Dynamic DNS), supports the Active Directory system.

** DNS **

Domain Name System (DNS) service is the basis for domain names. In addition, domain controllers, member computers and client computers are kept on the DNS.

LDAP ** **

LDAP (Lightweight Directory Access Protocol) is an industry standard directory access protocol. Provides access to Active Directory information. Active directory is an LDAP-compliant database. The Active Directory's database is the "ntds.dit" file. In a system that uses Active directory, it is necessary to take backup of "ntds.dit" file.

** Kerberos v5 **

Kerberos v5 is a standard protocol used for authentication within a domain. The Kerberos v5 protocol defines the user and network services.
The Kerberos v5 authentication system uses ticket information to access network services. This information is encrypted. An important part of the Kerberos v5 service is the Key Distribution Center (KDC). The KDC stores passwords and other account information on each Domain Controller as part of the Active Directory service.

## Active Directory Knowledge Concepts

** What is organizational unit (Ou)? **

Organizational unit (OU) is a container for users, groups and computers in the domain.
* Usage areas of organizational unit (Ou)

1. Delegate management
2. To make restrictions through group policy
3. Keep objects

** What is the Distinguished name? **

Each object in the Active directory has a name that will distinguish itself. This name is called "distinguished name". Distinguished names define the domain in which the object is located.

** What is the Principal name? **

User principal name consists of user name logon name and domain name. For example, the user named Eray in the nedir.com domain may be called Eray@nedir.com. The user principal name is used to join the network.

** What is the globally unique identifier? **

Windows 2000 assigns a 128-bit Globally Unique Identifier (GUID) to each created object. The GUID is a 128-bit number that is guaranteed to be a single GUID. When objects are created, they have a GUID assigned to them. The GUID can never be changed if the object is changed, even if the object has been moved. The applications can store the GUID of the object and access to the object becomes definite regardless of the current domain information.

** What is Kerberos? **

Kerberos is an authentication protocol used for authentication within a domain.
What are the necessary equipments for installing an Active Directory?

1. Hard disk partition formatted with Ntfs file system,
2. At least 250 Mb free hard disk space,
3. Server operating system,
4. Administrator user's information,
5. Network card,
6. Fixed internal ip address.

# ACTIVE DIRECTORY ENLARGEMENT

## Active Directory Control Components

External and internal attacks on Microsoft Active Directory services (Directory Services), which have been widely accepted in IT organizations, continue to maintain their popularity in the growing and evolving IT world. Active Directory services, which are critical to the organization's identity management and authentication processes, are one of the most important components that must be protected against long-term external and internal attacks.

A number of control items for managing the objects on the Active Directory reliably are mentioned under this heading. What has to be done in control materials has been emphasized, and how to do this has been left to system administrators. There can be many scripts on the internet - especially powershell - about how to automatically detect the objects specified in the control items. In addition, the following items and many more can be used to perform automatic control tools can also be used.

Actions to be performed as a result of the audit should be specified in the corporate policy. For example, after detecting user accounts that have not logged in for a long time, these accounts can be disabled for a period of time and then deleted completely after a while. It is also possible to examine when and by which user objects that are detected as similar.

** Note: ** PowerShell is installed with windows. The policy needs to be set in order to run the commands.


## Control Items for Active Directory User Accounts

User accounts, computer accounts, groups, OUs containing the attack surface must be identified and the corresponding action evaluated and measures applied.

### 1. Identification of User Accounts Using Common Account
Common account use is often a situation that can be tolerated in shift work, especially help desk or technical support. Common user accounts within the organization should be identified. Otherwise, it is possible to identify the identity of the user who performed the operation (IP address, time zone worked, ...).

### 2. Determining the Long Non-Logged User Accounts
User accounts that are not logged in for a long period of time (such as 3 weeks) within the organization should be identified. This period may vary according to the institutional policy. Such time and scope should be determined by taking into account situations such as holiday permits, overseas trips.

`Search-ADAccount -AccountInactive -TimeSpan 90.00:00:00 | where {$_.ObjectClass -eq 'user'} | FT Name,ObjectClass –A`

List of users who are inactive for a certain time (90 days):

`Search-ADAccount -AccountInactive -DateTime 10/15/2016 | where {$_.ObjectClass -eq 'user'} | FT Name,ObjectClass –A`

Lists inactive users since that date (since 10/15/2016):

### Detecting User Accounts That Never Changed Password 3
In many institutions a user account is created with a standard password when created. This password must be changed in the first session by the user who is the owner of that account. User accounts that have never changed their password should be detected.

`Search-ADAccount -PasswordNeverExpires | FT Name,ObjectClass -A`

### 4. Identifying User Accounts That Do Not Replace the Long Superserved Password
A password policy should be established and implemented within the institution as appropriate to the institution's policy. In the password policy, an appropriate value for the password change period should be given. User accounts that do not change their password for the specified time period should be detected. These user accounts, which do not change the long password and are seized by the password aggressors, can be used for subsequent attacks against the domain.

`Search-ADAccount –PasswordExpired`

Expired Password User List

`Get-ADUser -filter {Enabled -eq $True -and PasswordNeverExpires -eq $False} –Properties “DisplayName”, “msDS-UserPasswordExpiryTimeComputed” |`
`Select-Object -Property “Displayname”,@{Name=“ExpiryDate”;Expression={[datetime]::FromFileTime($_.“msDS-UserPasswordExpiryTimeComputed”)}}`

Expiration date

### 5. User Accounts That Can not Change Your Password
Application / service users, or some user accounts for certain reasons, may need to change their passwords. User accounts that can not change their password should be detected.

`Get-ADUser -Filter * -Properties CannotChangePassword -SearchBase “DC=mydomain,DC=com”| where {$_.CannotChangePassword} | sort-object {$_.samAccountName} | Select samAccountName﻿`

### 6. Password Change Non-Mandatory User Accounts
User accounts that do not require a password change should be identified, notwithstanding the password policy, primarily application and service user accounts.

`Search-ADAccount -PasswordNeverExpires | FT Name,ObjectClass -A`

### 7th Password Non-Destructive User Accounts
Despite the password policy, no end user accounts must be identified. This situation, especially seen in application and service user accounts, increases the attack surface.

`Search-ADAccount -PasswordNeverExpires | FT Name,ObjectClass -A`


### 8. Identification of Non-Password User Accounts
Because of the password policy, the existence of user accounts with empty passwords should be determined and made compulsory, although this is not a common occurrence in corporations.

`$Users = Get-ADUser -searchscope subtree -ldapfilter "(&(objectCategory=User)(userAccountControl:1.2.840.113556.1.4.803:=32))" `
`$newPassword = (Read-Host -Prompt "Provide New Password" -AsSecureString)`


`foreach ($user in $Users)`
    `{`
    `Set-ADAccountPassword -Identity $User.samaccountname -NewPassword $newPassword -Reset`
    `Set-ADAccountControl $User.samaccountname -PasswordNotRequired $false`
    `}`


### 9. Determining Unethical User Accounts to Be a Password
Similar to the previous check, user accounts that do not have to be passwords should be detected. The above script can be used.

### 10. Determining the Expired User Accounts
Some user accounts (consultant, system support, trainee, etc.) can be created on an ongoing basis according to the institution's policy. No transactions can be made with these accounts after this period. User accounts that have expired (expire) at the institution should be identified.



`Search-ADAccount –AccountExpired` 

List Expired Accounts   

### 11. Identification of Apprentice-Separated User Accounts
In most of the institutions, centralized identity management is not yet fully active. As a result of the operations that can be performed with the user account which has been separated from the work, the employees of the institution and the institution can be in a difficult situation. For this reason, user accounts that are disconnected from the organization should be identified. Furthermore, the use of user-independent designs for authorization processes increases security.

`Disable-ADAccount -Identity burak ugur `

Disable User Account

### 12. Determining Non-Personnel User Accounts
User accounts created in the domain of the counseling, system support, internship should be determined. It is recommended that these accounts be created on an ongoing basis while being created. It is also advisable to establish special structural units (OUs) for these accounts and to implement group policies that are tightened to objects under this OU.

### 13. Determining the User Accounts in the "Users" Container
When a user is created, it defaults to the container named "Users". Since the default group policies are applied to objects in a container, the presence of the user account under "Users" causes control loopholes. For this reason, user accounts in the "Users" container must be detected. To increase the controls on user accounts that are newly added to the domain and to better track the added but not yet active objects in the domain; It is recommended that these accounts be created under a tightened OU. Once the user account has been processed and the group policy has been added, it is added to the bottom of the OU to increase the security.

`(!(|(memberof=CN=Group1,dc=domain,dc=com)(memberof=CN=Group3,dc=domain,dc=com)(memberof=CN=Group3,dc=domain,dc=com)))`

### 14. Identification of Dial-in Connected User Accounts
Users with dial-in connection rights should be identified. Instead of a dial-in connection for remote access, methods that will more reliably delegate institutional needs (such as SSL VPN) should be preferred.

`Get-QADUser -IncludeAllProperties | ?{$_.msNPAllowDialin -eq $true} |Select Displayname,mailnickname`

### 15. Identification of User Accounts with Unnecessary Identification Information
A lot of information about user accounts can be obtained by any user. This information is also used in attacks on the domain. It is recommended that unnecessary information about user accounts is not stored in the Active Directory.

### 16. Identification of User Accounts with Incomplete Identification Information
When considered in terms of auditing, the definitions defined by the institutional policy must be found in each user account and user accounts without standard definitions should be identified.

### 17. Identification of User Accounts Not in the Naming Standard
How to set up user accounts for institutional policy should be determined. The use of the registration number (36146), the use of the name and surname of the staff in different forms (remzi.karadayioglu, rkaradayioglu, r.karadayioglu, karadayioglu.remzi ...) should be determined as a standard. It is also recommended that a standard be established for staff with the same name and sibling, two or more isps or swelling. User accounts that do not meet the specified naming standard should be identified.

### 18. Identifying Common User Accounts That Are Members of Critical Groups
In the domain, some groups have more authority than others. Some of these groups may be built-in groups (Domain Admins, Enterprise Admins, ...) as well as some groups (Oracle Admins, Microsoft System Administrators, Active Device Management Group, ...) may have been created later. Groups with critical authorities in the domain must be identified and user accounts that are members of those groups must be identified.

`Get-ADGroupMember "Domain ADmins" | select name,distinguishedName`

### 19. Identification of No Gruba Non-Member Accounts
User accounts that do not have group membership should be identified.

`$DomainsAdminsDn = (Get-ADGroup 'Domain Admins').DistinguishedName`
`Get-ADUser -Filter { -not (memberof -eq $DomainsAdminsDn) }`
`# OR`
`Get-ADUser -LDAPFilter "(!(memberof=$DomainsAdminsDn))"`

### Determining 20th Non-Member Groups
Blank groups should be identified, with no members in it.

`Get-ADGroup -Filter {GroupCategory -eq 'Security'} | ?{@(Get-ADGroupMember $_).Length -eq 0}`

### 21. Identification of groups that are not in the naming standard
As in user accounts, groups that apply to the naming standard established by the organization should be identified.

### 22. Identification of Authorizations of Critical Groups
It has already been mentioned that domain-based authorization is required instead of user in the domain. The competent authorities of these groups should be identified.

### 23. Determining Unused Computer Accounts That Are Long Running
As with user accounts, long-used unused computer accounts should be detected.

`$then = (Get-Date).AddDays(-60) # The 60 is the number of days from today since the last logon.`

`Get-ADComputer -Property Name,lastLogonDate -Filter {lastLogonDate -lt $then} | FT Name,lastLogonDate`

### 24. Identification of Computer Accounts That Are Not of the 24th Standard
Groups that apply to the naming standard established by the organization, such as in user accounts and groups, should be identified.

### 25. Detecting Disable Computer Accounts
As with user accounts, computer accounts that have been disabled should be detected.

`Get-QADComputer -ldapFilter ‘(userAccountControl:1.2.840.113556.1.4.803:=2)’`


### 26. Identification of Computer Accounts in "Computers" Container
Computer accounts in the "Computers" container should be located as in the user accounts in the Users container.

`Get-ADComputer -Filter * -Properties MemberOf | Where-Object { $_.MemberOf -NotIn "{CN=GROUP NAME,OU=Computer Groups,OU=Groups,DC=DOMAIN,DC=local}" }`

### 27. Identification of Non-Objective Structural Units
As with the groups, empty structural units (OUs) within which no members are found should be identified.

`Get-ADOrganizationalUnit -Filter * | `
`Where-Object {-not ( Get-ADObject -Filter * -SearchBase $_.Distinguishedname -SearchScope OneLevel -ResultSetSize 1 )}`


### 28. Identification of Structural Units Which are not Name Standard
Groups of users and computer accounts that apply to the naming standard established by the organization, such as in groups, should be identified.

### 29. Identification of LANs Not Specified in the Site
The site is a physical structure with strong network communication with each other. The site is designed for network speed and traffic capacity. Especially, the site structure needs to be well designed so that logon and replication operations can be performed more quickly. A Site may contain one or more subnets. Thus, a user authenticates using the domain controller (DC) within the same site. Similarly, a domain controller uses Site and Subnet information that is created to perform the replication operation with a domain controller in the same site. If there is no domain controller in the same site, the domain controller on the different site is searched. It is recommended that each local network (LAN) in the home be defined on the Active Directory even if there is no domain controller in it. For this reason, local networks not specified in the Site should be identified.

### 30. Detection of Unregistered LANs on the DNS
Domain Name System (DNS); Is a system used to name computers and network services on the network. DNS is a mandatory role for the Active Directory structure. In Microsoft environments, clients use DNS to locate the domain controllers and other service servers in the network. If there is a problem on the DNS, there will be problems accessing it. It is recommended to have records of all local networks on Microsoft DNS, which is integrated with Active Directory. For this reason, local networks belonging to the organization not registered on the DNS should be identified.

## BIOS Configuration Control Items

To prevent physical attack, local user information must not be retrieved from the SAM file. Local user information can be obtained online with local administrator rights or offline using an operating system. To this end, users should not have local administrator rights and the BIOS settings must be configured appropriately.
In order to configure the BIOS settings, at least the following settings need to be applied.

1. Password protection must be added to the computer's BIOS setting configuration. These passwords are highly complex and are recommended to be different for each computer. Special hardware should be preferred in order to not reset the BIOS password when the computer's battery is removed.

2. The BIOS setting of the computer must be checked and made sure that it is initialized from the hard disk first.

3. Full disk encryption must be performed using solutions such as Bitlocker to prevent access to the data when the computers are turned on offline. The data in the disc will not be read.

4. Even if the information of the local users is accessible, both the LM summaries should not be saved and the password must be set too complicated in order to obtain the password. However, because of the weakness of the authentication mechanisms in the Windows operating system, it is possible to spread to other computers using password summaries without getting the passwords clear. For this reason, the operations at the top should be performed to ensure that the SAM file can not be accessed.


## Network Configuration Control Items

As a result of the network scan, it should be possible to remove as little information as possible. For this purpose, network settings must be tightened and configured.
In order to configure network settings, at least the following settings need to be applied.

1. Access to the affected computers must be controlled with active devices in the environment. Only the necessary IP or IP blocks should be accessible. Port control should also be performed. In particular, access to network connections to servers at critical locations should be controlled. In order to be aware of the scan operations performed in the environment, necessary solutions should be used to detect and prevent abnormal network traffic.

2. All unnecessary services on computers must be turned off. Thus, the attack surface is reduced. For service security, users running the service should be checked, the passwords of the service accounts created outside the default must be set to be complex and long, locked, periodically changed.

3. When spreading over computers, administrative shares are used. For this reason, administrative shares need to be closed. If administrative shares are required for the administrative operations in the domain, the right to perform transactions on administrative shares is required only for the specific users who will perform these operations. For this purpose, the following key values ​​must be set to 0.
 
* HKEY_LOCAL_MACHINE \ SYSTEM \ CurrentControlSet \ Services \ LanManServer \ AutoShareServer
* HKEY_LOCAL_MACHINE \ SYSTEM \ CurrentControlSet \ Services \ LanManServer \ AutoShareWks
 
4. TCP / IP security in computers should be emphasized. For this purpose, settings can be made from the internet options as well as necessary settings in the registry.

## Implementation of Updates

In order to ensure that vulnerability scans in the domain penetration testing steps can not be effectively performed, it is necessary to ensure that as little information as possible is extracted as a result of vulnerability scanning. For this purpose, network settings must be configured appropriately and updates should be made on systems that can access computers or domains in the domain.
For patch management, at least the following settings need to be applied.


1. The most important element of the update is to set up a patch management policy, to set, implement, and continuously develop a patch management policy to be implemented on the entity side.

2. Periodically, vulnerability scanning should be performed on systems that are enabled to access the domain and domain. It is recommended to use different tools if possible. Thus, some weaknesses that can not be detected by a vehicle can be detected by other means. In addition, the tools used must be kept up to date with the most up-to-date vulnerabilities, and the update maintained.

3. Ensure security in the domain environment, such as anti-virus, intrusion detection and prevention systems, anomaly detection systems, etc., so that their mission systems are up-to-date and have the latest signatures.

4. The identified weaknesses should be assessed within the institutional update management policy. Critical weaknesses should be distributed and deployed centrally to affected computers as soon as they have passed through the policy-defined steps. Computers that do not receive updates and are not installed should be identified and updated to get the latest updates.

5. In order to reduce the attack surface, only necessary programs should be found on the computers and the version control of these programs should be done at certain intervals.

6. To be informed about the latest updates and weaknesses, it is necessary to subscribe to security bulletins, blogs, mailing groups belonging to the systems used in the institution.

## Image Configuration

In the propagation step performed in domain penetration tests, other computers should not be accessed using the local administrator user password information (abstract or explicit) that is obtained in some way on a domain computer. For this purpose, the images used in the institution should be appropriately created and customized.
For image configuration, at least the following settings need to be applied.

1. Images should be updated and used in the most up-to-date format. Security templates are available for tightening operations. The following resources may be preferred for security templates:

* Http://www.bilgiguvenligi.gov.tr/kilavuz-dokumanlar/index.php
* Https://benchmarks.cisecurity.org/downloads/multiform/
* Http://web.nvd.nist.gov/view/ncp/repository

2. Special group policies must be used for these computers by ensuring that a computer that is added to the domain is redirected to a special OU (with redircmp or scripts that can be prepared). Thus, automatic tightening of a computer added to the domain can also be performed.

3. When the operating system is set up using images, only the creation of the user as required will reduce the attack surface. Users with local administrative rights must be created or controlled.

4. One of the most basic methods for protecting against domain attacks is to create a trap user. For this purpose, three steps can be performed on the local primitive used in the domain.

* The built-in local administrator (Administrator) on the computer is disabled and updated so that the name is "Test" or "Trial". The password is long and complicated. This can be done using the Preferences feature in group policies as follows.

* After the actual local administrator user's identity is updated, a trap user is created with the same local administrator definition ("Built-in account for administering the computer / domain") as the local administrator, with the user name Administrator defined. Trap user password can be very long and complicated, making it difficult to get the password open. Also, by disabling this user, the attacker can be made to lose time. This can be done using the Preferences property of the process group policies as follows.


** Note: ** The trap user can be used for preventive purposes as above or for fixing purpose. For this purpose, the trap user password is set short so that it can be easily obtained. It is then logged on once with this account, leaving the account active. By keeping audit records of the transactions made with this account, it is possible to be notified instantly from the transactions made with these accounts. When using this method, make sure that the instant communication system works effectively.

* As a final step, the created trap user can be made a member such as Users or Guests, and all rights on the computer are taken.

** Note: ** Trap user creation is a very common method. For this reason, it is possible to detect SID values ​​of experienced users or experienced attackers during intrusion testing. Also, setting a password via Preferences is not a very reliable method when creating a trap user. A presentation on the subject is as follows:

http://www.carnal0wnage.com/papers/lares-gpp.pdf. For this reason, it is recommended to use customized applications or scripts for managing local administrator passwords.

* With some special applications, both password changes can be provided automatically, differently, randomly and periodically; As well as for which purpose these passwords are used by the user and for what purpose. The use of these applications will facilitate the management of local users.

* Local administrators can also be given passwords using scripts. For this purpose, customization of the computer name (hostname) allows differentiation of local administrator passwords. An article about local administrators and centralized management of BIOS passwords for automatic / differentiating is published in the Information Security Gate:

https://www.bilgiguvenligi.gov.tr/kurumsal-guvenlik/merkezi-olmayan-parolalarin-yerel-yonetici-bios-vs.-yonetiminde-guc-parolasi-yaklasimi.html

# Use of Critical Accounts

In the research step carried out in the domain penetration tests, it must be ensured that information about critical users can not be obtained in the logged-on computers. For this purpose, the critical accounts in effect must be used appropriately.

Users with critical accounts must have two separate accounts: the authorized user account used for administrative operations on the domain and the unauthorized user account that the day-to-day operations of the manager with this critical account. For the use of critical accounts, at least the following measures need to be applied.

1. You must not log on to any computer except the authorized account and DC. If there are open sessions, these sessions must be closed. If necessary, group principals should be organized so that critical users in the domain can not log on to clients that are not required to log on to these accounts, including client machines and some servers in the DMZ network. Groups such as help desk or support groups should be allowed to log in and maintain these systems instead of those critical to the domain. If the permissions of these allowed users are well-defined, then only the necessary permissions must be granted. Today, penetration testing uses applications that open passwords in the open session and provide passwords explicitly in RAM. Three basic measures can be taken against this practice:

* Ensure that no information is available on the RAM. For this purpose, the computer must be restarted when the session is closed.

* These applications use security packages (HKEY_LOCAL_MACHINE \ SYSTEM \ CurrentControlSet \ Control \ Lsa \ Security Packages). Removing unnecessary ones from these packages will reduce the attack surface. However, removal of packages such as TsPkg or Kerberos, which are required in the domain, is not recommended because it can cause difficulties in authentication operations.

* The characters that are combined with the ALT key ('£', '¨¨', '€', 'æ', 'ß', '' ', etc.) must be used in order to not be able to read or complete the password information on RAM. A screenshot showing that one of the frequently used tools in the domain penetration tests and the information of the users with logon information on RAM is obtained as follows. The following screen image shows that the password for the local user "Local Administrator" is "Aa12345", but the password for the user with the password "S1ber% Guvn1k" is "1server% GUvn1k".

** Note: ** It is also important to note that many operations, such as a critical user, can be performed without the password being cleared. It is also possible to obtain these characters by using more advanced tools or by expanding the character set in the application. However, some systems may not work correctly when using a password that is not standard characters. For this reason, there is no need to keep the critical user process in effect on any computer. For this reason, as the most secure method, the computer needs to be launched precisely.
2. Processes must not be started on any computer other than the DC with the critical fields. If there is an initiated process, these processes must be terminated. In addition to terminating processes, it is recommended to restart the computer.

3. Only sessions with domain management should be performed in the session opened on the domain controller (DC) with the authorized accounts. An unauthorized account and a non-critical computer must be used for special transactions.

4. Alarms must be generated to provide instant notification during critical transactions with authorized accounts. Some situations where an alarm can be generated are as follows:

* Adding or removing users from critical groups in the domain

* Authority change actions on critical groups or users in the domain

* Update, authority transfer, authorization change operations on group policies

* Changes to the scope or type of critical groups

5. The names of authorized and unauthorized user accounts should not be similar to each other. Thus, the detection of the computer of the administrator in the domain is partially difficult, and it takes more time to obtain a critical piece of information that can be obtained from the domain administrator's computer.

6. When a user logs on to a computer for the first time, some information is generated on the computer. For example, some updates are made to the Registery Editor values, and some files are automatically created under C: \ Users in Windows 7 operating system. This information is automatically generated during the "Research" step, one of the steps in penetration testing and domain attacks. For this reason, group policies and scripts can be used to automatically delete this information when critical users (except the Domain Admins group, members of the groups such as Help Desk, can be seen as critical groups) log out of sessions other than their own computers.

## Other Safety Precautions

There are many measures that can be taken outside of the above measures to protect against domain intrusion tests and attacks that can be performed in the domain. Other basic measures are as follows:

1. The password policy must be set appropriately to protect against brute-force attacks. For this purpose complex, long, frequently updated, non-repetitive passwords should be used. Specific password policies should be specified for critical users. For this purpose, shadow groups can be created and Fine-Grained Password Policies can be applied to these groups.

2. Ensure that users do not log on to their computers as administrators. Operations that need to be performed with administrator rights must be performed by a special group (such as help desk) and the computer must be restarted after the necessary actions are taken.
3. At least on the principle of authority, local computer users and domain users should be entitled to rights only in the direction of their duties. Short-term necessary rights should be monitored and supervised; These rights should be revoked after the transaction is finished. Especially systems running with agents such as antivirus, DLP should be run with specially created and authorized service accounts which should not be run with the rights of critical users in the domain. In the case of operation with critical account authorities, a user with administrator authority on the relevant machine can go to the administrator role in the domain by taking the token (token) of that account or leaping to the process and create a user who is a member of Domain Admins or Enterprise Admins groups Not notified). At least one side of the competence principle can be considered as the field where the competent is practiced. Especially for critical operations, it is recommended that the authority of the user who performs the operation is not limited, and that the system (computer) of the authorized user is also a computer having limited authorization. That is, users with certain authority, such as help desk, can use the RDP or some other system to safeguard the security of the machine (the machine that the machine used for the enterprise task) accesses to the computer of the institution to be a virtual machine or remote machine It will increase.

4. It is often the case that the passwords of members on linked sites like Linkedin, Hotmail, Facebook, or the summaries of passwords are taken over by attackers. It is therefore recommended that staff in the domain (especially those accessing critical systems) not use their passwords for signing in and connecting to systems within the organization, outside the organization (blogs, social networking sites, news sites, etc.). It is also advised that their passwords are not similar to their passwords - they are not predictable.

5. It is recommended that the staff of the institution should not keep their institutional passwords clearly, store passwords, or at least store them in encrypted MS Office programs. Given that some passwords, passwords, passwords, root, admin, etc. are scanned and password files are searched according to some keywords in the "Research" step, which is betting during the leak test steps, additional security will be provided so that the names of the files stored in the passwords are not easily guessed.

6. Security systems such as firewalls, UAC in computers should be active. It is recommended that the operating system enable the administrator approval mode during the rights escalation process.

7. There should be no critical information on computers or shares. Some of these critical information are as follows:

* Critical information stored without passwords (especially passwords of critical users and IP or session information of critical servers)

* Scripts used for scheduled tasks or special operations include user account and system information

* RDP, SSH or FTP connection files used for connection to critical systems and saved in session information

8. Remote access (RDP, SSH, FTP, ...) to critical servers such as domain controller (DC) should be blocked. Critical servers should be accessible from the environment where physical security precautions are taken. Where this is not possible, only remote connections from certain addresses should be allowed. In addition, it is recommended to use RODC servers if you need to install an domain controller in environments where security is not as good as security. A detailed article on the RODC is published at the Information Security Gate: http://www.bilgiguvenligi.gov.tr/microsoft-guvenligi/windows-server-2008-salt-okunur-etki-alan-details.html

9. Every security measure to be implemented must be well planned, tested, and then implemented. Measures should be audited before and after.

10. In organizations with different domains, each domain must be abstracted as much as possible from the other domains so that other domains can not be accessed from the infected domain. This is an empty root domain. In addition, users in critical domains (Enterprise Admins) in the root domain should not be able to log on to subdomains. In addition, trust relationships between domains are established; Attention must be paid to the transitivity, direction and type of the relationship, selective authentication should be used. Thus, the attack surface is collapsed.

11. The servers in the DMZ must be operated stand-alone or managed with a separate domain outside the institution's domain of influence. The new domain, which will be created separately, should not be related to the corporate domain. System administrators managing two different domains must be different or use different / dissimilar account information.

12. During the infiltration tests and domain attacks, the passwords of the active accounts and the local accounts of the computers in the institution can be obtained in clear and concise form. Therefore, in case of an attack or domain penetration test, the local users and domain users passwords on the computers must be changed. Users of the domain may be expected to make changes to the group policies to change their passwords, but it is recommended that staff change access to critical systems (database, active device, etc.) or those that have access to critical assets (such as customer information) for the organization. Similarly, local users' passwords on critical machines must be changed, local administrator passwords must be set differently.

** Note: ** Prior to domain penetration testing (and at any time during the attack and at certain times) it is recommended that critical systems be removed and reliably protected. It is recommended that emergency action plans be prepared for actions to be taken in the event of a problem.

13. Passwords of personnel from intermediate systems that query domain authentication to domain controllers (for example, from servers with CAS role for Exchange Server 2010) can be explicitly taken from some processes. This can also be used for a number of institutional improvements. For example;

* Can be used for internal training. It can be stated that the patio should not use passwords similar to those used in private life. In particular, it should be ensured that the personnel who have access to the critical systems and the data have different passwords.

* Can be used in audits. Records of access to certain object accesses, including the receipt of dump of these processes on these servers, must be logged and controlled such that they comply with the principle of separation of powers (by a group other than the administrators of the system, such as the Security Unit).

* Can be used in tightening. Using the obtained passwords, it is possible to check whether the passwords used by the staff are strong or not. Easy to use passwords, brute-force attacks with the password can be detected staff should be warned.

14. Microsoft uses cached credentials to ensure continuity of the system. This information enables you to log in to the domain account and gain access to some systems without having access to the domain controller. However, this situation can be exploited by attackers. An attacker who seizes a computer and performs brute-force attacks - without the hassles of account locking, logging, password cracking - can retrieve the user's credentials. For this reason, it is recommended that information on the last sessions of critical users should not be stored on the computer.

15. During the infiltration tests, it is important to remember that the users performing the penetration tests and all the authorities granted to these users' computers are revoked. In addition, all personnel performing penetration tests, all users created during the test, and any changes they make must be reversed.

16. Except for the technical measures to be implemented, it is beneficial to draw more attention to the two basic points.

* The staff working at the institution is perhaps the weakest public for the institution. Just as a chain is as strong as its weakest link, the security of an institution is as reliable as its weakest component. For this reason, it should be ensured that the necessary safety training and awareness are provided to the institution personnel. Awareness raising training should be organized at appropriate levels, including personnel who are new to the job or who are not working in technical jobs, and these trainings must be measured, improved and maintained. Particularly awareness should be provided against social engineering attacks.

Perhaps the most important measure is: Senior Management Support. Implementation and continuity of technical operations against domain attacks are very important issues. However, these measures can lead to the reaction of institution personnel. For example; The top management must not refrain from financial and moral support for the reactions that may be encountered in situations such as having the staff have to create a password of at least 8 characters, Thus, measures will be taken against situations that will not only protect the institutional image and image, but also put the country in a difficult situation.