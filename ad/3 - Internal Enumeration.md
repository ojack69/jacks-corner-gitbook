# Internal Enumeration

## Network Credentials Injection

Often, in security assessments, you will have network access and have just discovered AD credentials but have no means or privileges to create a new domain-joined machine. So we need the ability to use those credentials on a Windows machine we control.

With the command `runas` is possible to inject the discovered AD credentials in memory and then **use them for network level authentication** (Kerberos or NTLM) and interact with domain services even though the machine is not joined to the domain.

```shell
runas.exe /netonly /user:<domain>\<username> cmd.exe
```

- **/netonly** - Commands are executed locally on the computer will run in the context of your standard Windows account, but any network connections will occur using the account specified here.
- **/user** - The details of the domain and the username. It is always a safe bet to use the **Fully Qualified Domain Name (FQDN)** instead of just the **NetBIOS** name of the domain since this will help with resolution.
- **cmd.exe** - This is the program we want to execute once the credentials are injected. This can be changed to anything, but the safest bet is cmd.exe since allows then to launch any other program with the credentials injected.

**Note**: it's always helpful to run the first cmd as Administrator since this will inject and Administrative token in the CMD. **This DOES NOT give you administrative privileges on the network**, it just ensure that any **local** command gets executed with administrative privileges.

In a scenario where the attacker has no direct network access to the AD network BUT it manages to obtain a local account hash and, performing pass the hash, it connects to a remote machine into the AD network,  when using tools like `evil-winrm`, `impacket-smbexec` or `impacket-wmiexec`, `runas.exe` password prompt will not work. In thise cas, it's possible to obtain the same result using [RunasCs](https://github.com/antonioCoco/RunasCs): 

```powershell
# Powershell wrapper
. .\Invoke-RunasCs.ps1
Invoke-RunasCs -Domain <domain> -Username <user> -Password <password> -Command '<command>' -LogonType 9

# C# Executable
.\RunasCs.exe <user> <password> '<command>' -d <domain> -l 9 
```

**Note**: `-l 9` / `-LogonType 9` = `LOGON32_LOGON_NEW_CREDENTIALS`, which is exactly what `runas /netonly` does - current session stays as your local user, but any outbound network auth uses the injected domain creds.


Once the previous `runas` command get executed, the network credential gets injected into memory; all network communication generate from application executed from the opened command line terminal will use these injected credentials for authentication.
For example, it's possible to run the **Microsoft Management Console (MMC)** and visually enumerate forests, domain, OUs, and objects. 

Another example is to launch `sharphound` from the attacker-controlled machine with the credentials injected; this allows to circumvent the problem of AVs blocking `sharphound`, **even though, it remains a noisy tool and it can still be detected by blue teams**. 

- If MMC is not installed, enable **Remote Server Administraton Tools (RSAT)** from control panel.

Enumeration with the Microsoft Management Console (MMC):

```shell
mmc.exe # eventually run in previous runas cmd terminal
```

In MMC:

1. Click **File** -> **Add/Remove Snap-in**
2. Select and **Add** all three Active Directory Snap-ins
3. Click through any errors and warnings  
4. Right-click on **Active Directory Domains and Trusts** and select **Change Forest**
5. Enter the target domain as the **Root domain** and Click **OK**
6. Right-click on **Active Directory Sites and Services** and select **Change Forest**
7. Enter target domain as the **Root domain** and Click OK
8. Right-click on **Active Directory Users and Computers** and select **Change Domain**
9. Enter target domain as the **Domain** and Click **OK**
10. Right-click on **Active Directory Users and Computers** in the left-hand pane  
11. Click on **View** -> **Advanced Features**
### Force NTLM Authentication over Kerberos

When the **hostname** is provided, network authentication will attempt first to perform Kerberos authentication since Kerberos authentication uses hostnames embedded in the tickets. 
- **if the IP is instead provided, it's possible to force the authentication type to be NTLM**.

In some scenarios, this can be useful to avoid detection.

## SYSVOL

**SYSVOL** is a folder that exists on all domain controllers. It is a shared folder storing the **Group Policy Objects (GPOs)** and information along with any other domain related scripts. It is an essential component for Active Directory since it delivers these GPOs to all computers on the domain. Domain-joined computers can then read these GPOs and apply the applicable ones, making domain-wide configuration changes from a central location.

- **Any AD account, no matter how low-privileged, can read the contents of the SYSVOL directory.**

It is good to enumerate its contents since there may be some additional AD credentials or other useful information in there.

## DNS Enumeration

By default any user in Active Directory can enumerate all DNS records in the Domain or Forest DNS zones, similar to a zone transfer .

Dump DNS record from DC with [adidnsdump](https://github.com/dirkjanm/adidnsdump):

```shell
adidnsdump -u '<domain>\<user>' -p '<password>' <target host>
```
## Command Line & Powershell Enumeration

CMD has a built-in command that we can use to enumerate information about AD, namely `net`. The `net` command is a handy tool to enumerate information about the local system and AD.
No additional or external tooling is required, and  `net` commands are often not monitored for by the Blue team. However,  `net` commands must be executed from a domain-joined machine. If the machine is not domain-joined, it will default to the WORKGROUP domain.
Moreover,  `net` commands may not show all information. For example, if a user is a member of more than ten groups, not all of these groups will be shown in the output.

PowerShell permits to obtain more complex enumeration results thanks to his **cmdlets** within the **Active Directory Module** generally installed via *RSAT* toolkit\*. Moreover, various advanced enumeration cmdlets exists, such as the  [PowerView](https://github.com/PowerShellMafia/PowerSploit/blob/dev/Recon/PowerView.ps1) script, part of the "Recon" module of the [PowerSploit](https://github.com/PowerShellMafia/PowerSploit) collection. A .NET port for `PowerSploit` is [SharpSploit](https://github.com/cobbr/SharpSploit).
Another alternative is [ADRecon](https://github.com/adrecon/ADRecon).

- Using **Active Directory Module** there are very low chances of detection by AV, very wide coverage by cmdlets, good filters for cmdlets, signed by Microsoft etc. 
- However, PowerShell is often monitored more by the blue teams than Command Prompt and the AD-RSAT tooling need to be installed. The alternative is to use other, potentially detectable, enumeration scripts.
- PowerSploit has been deprecated and is no longer mantained!

\*Note: If *RSAT* is not available, it's possible to directly import the [Active Directory Module's DLL](https://github.com/samratashok/ADModule) with the `Import-Module` PowerShell cmdlet. **This operation does NOT require elevated privileges**.

A more manual enumeration is possible by using  powershell's **Windows Management Instrumentation (WMI)** cmdlet. WMI is the infrastructure for management data and operations on Windows-based operating systems generally used to automate administrative tasks on remote computers.
WMI has a provider called `root\directory\ldap` which can be used for interaction with the active directory environment. Each class contained in this is provider is prefixed; each prefix has a meaning:

- Classes with `ds_` prefix are dynamic. These classes are the only ones useful to us since they allow retrieval of instances.
- Classes with `ads_` prefix are abstract.
- Classes with `win32_` prefix contain data about processes, users, groups, events, etc.

\*Note: by default WMI provides remote access only to **local administrators**. In order to run WMI commands against a remote computer, the user used must be also a local administrator on the remote computer.

### Command Line Enumeration

List all registered SPNs in a DC:

```shell
setspn -T <domain> -Q */*
```

Enumerate all users in the AD:

```shell
net user /domain
```

Get details about a user in the AD:

```shell
net user <user> /domain
```

Enumerate all groups in the AD:

```shell
net group /domain
```

Get details about a group in the AD:

```shell
net group <group> /domain
```

Get details about domain password policy:

```shell
net accounts /domain
```

List applied GPO:

```shell
gpresult /R /V 
```

### Powershell Enumeration

Get domain information:

```powershell
# PowerView
Get-NetDomain [-Domain <domain>]

# AD Module
Get-ADDomain [-Identity <domain>]
```

Get domain SID:

```powershell
# PowerView
Get-DomainSID

# AD Module
(Get-ADDomain).DomainSID
```

Get a list of all operating systems on the domain: 

```powershell
# PowerView
Get-NetComputer
Get-NetComputer -OperatingSytem "*Server 2019*"
Get-NetComputer -Ping

# AD Module
Get-ADComputer -Filter * -Properties *
Get-ADComputer -Filter 'OperatingSystem -like "*Server 2016*"' -Properties OperatingSystem | select Name,OperatingSystem
Get-ADComputer -Filter * -Properties DNSHostName | %{Test-Connection -Count 1 -ComputerName $_.DNSHostName} # Ping
```

**Note**: the existence of a computer object does not necessarily imply that in the network this computer really exists i.e. it could be just be an object in the LDAP but not mapped with a real computer or VM.

Gets a list of all users on the domain (`PowerView`):

```powershell
# PowerView
Get-NetUser | select cn

# AD Module
Get-ADUser -Filter * -Properties *
```

Get list of admin domain users:

```powershell
# AD Module
Get-ADUser -Filter * -Properties * | select name,adminCount
```

Get details about a user in the AD:

```powershell
# PowerView
Get-NetUser -Identity <username>

# AD Module
Get-ADUser -Identity <user> -Server <DC> -Properties *
```

Get user last set date for password:

```powershell
# PowerView
Get-NetUser | select cn,pwdlastset

# AD Module
Get-ADUser -Filter * -Properties * | select name,@{expression={[datetime]::fromFileTime($_.pwdlastset)}}
```

Get user wrong password count:

```powershell
# PowerView
Get-NetUser | select cn,badpwdcount

# AD Module
Get-ADUser -Filter * -Properties * | select name,badpwdcount
```

Get the list of all available users' properties:

```powershell
# PowerView
Get-NetUser | select -First 1 | Get-Member -MemberType "*Property" | select Name

# AD Module
Get-ADUser -Filter * -Properties * | select -First 1 | Get-Member -MemberType "*Property" | select Name
```

Search user by property:

```powershell
# PowerView
Get-NetUser | where -Property Description -Like "*built*" | select name,description

# AD Module
Get-ADUser -Filter 'Description -like "*something*"' -Properties Description | select name,description
```

Check whether the current user has local admin access on a computer:

```powershell
# PowerView
Find-LocalAdminAccess -Verbose # Automated: uses Invoke-CheckLocalAdminAccess for every machine on the current domain

# PowerView
Invoke-CheckLocalAdminAccess -Computer <computer name>

# Useful when RPC and SMB, generally used by Find-LocalAdminAccess, are blocked
Find-WMILocalAdminAccess
Find-WMILocalAdminAccess -ComputerFile .\computers.txt -Verbose
Find-PSRemotingLocalAdminAccess 
```

- [Find-WMILocalAdminAccess.ps1](https://github.com/RedTeamMagic/Powershell/blob/main/Find-WMILocalAdminAccess.ps1)
- [Find-PSRemotingLocalAdminAccess.ps1](https://github.com/RedTeamMagic/Powershell/blob/main/Find-PSRemotingLocalAdminAccess.ps1)

**Note**: running those script for chunks of machines instead of a single run (all domain machines) can lower the chances to be detected since they generate an high  activity.

Find local admins on all machines of the domain (needs administrator privs on non-dc machines:

```powershell
# PowerView
Invoke-EnumerateLocalAdmin -Verbose # Automated: uses Get-NetLocalGroup on every computer in the domain
```

Find computers where a domain admin (or specified user/group) has sessions:

```powershell
# PowerView
Invoke-UserHunter # Automated: queries the DC of the current or provided domain for members of the given group (Domain Admins by default) using Get-NetGroupMember, gets a list of computers ( Get-NetComputer) and list sessions and logged on users ( Get-NetSession/Get-NetLoggedon ) from each machine.
Invoke-UserHunter -GroupName "RDPUsers"
Invoke-UserHunter -CheckAccess # To confirm admin access
Invoke-UserHunter -Stealth # it goes for high traffic servers (DC, File Servers and Distributed File servers) for less traffic generation
```

Enumerate domain groups:

```powershell
# PowerView
Get-NetGroup
Get-NetGroup -Domain <targetdomain>
Get-NetGroup -GroupName "*admin*"
Get-NetLocalGroup -ComputerName <computer name> # Local group (needs admin privs on non-dc machine)

# AD Module
Get-ADGroup -Filter * -Properties *
Get-ADGroup -Filter 'Name -like "*admin*"' | select Name
```

Enumerate **domain** groups membership:

```powershell
# PowerView
Get-NetGroupMember -Identity "Domain Admins" -Recurse # By group
Get-NetGroup -UserName <username> # By username
 
# AD Module
Get-ADGroupMember -Identity "Domain Admins" -Recursive # By group
Get-ADPrincipalGroupMembership -Identity <username> # By username
```

**Note**: `-Recurse` and `-Recursive` are needed to expand memberships of nested groups.

Enumerate **local** groups membership (needs administrator privileges on non-dc machines)(`Powerview`):

```powershell
Get-NetLocalGroupMember -ComputerName <computer name>
Get-NetLocalGroupMember -GroupName <group name>
```

Get domain policy (`PowerView`):

```powershell
Get-DomainPolicy [-Domain <domain>]
(Get-DomainPolicy)."SystemAccess"
(Get-DomainPolicy)."KerberosPolicy"
```

Get the list of active logged users on a computer (needs admin privileges on the target)(`Powerview`):

```powershell
Get-NetLoggedon -ComputerName <computer name>
```

Get locally logged users on a computer (needs remote registry on the target - started by-default on server OS)(`PowerView`):

```powershell
Get-LoggedonLocal -ComputerName <computer name>
Get-NetSession -ComputerName <computer name>
```

Get the last logged user on a computer (needs administrative rights and
remote registry on the target)(`PowerView`):

```powershell
Get-LastLoggedOn -ComputerName <servername>
```

Enumerate SMB shares for current computer (`PowerView`):

```powershell
Get-SmbShare
```

Find shares on hosts in current domain (`PowerView`):

```powershell
Invoke-ShareFinder -Verbose
Invoke-ShareFinder -Verbose -ExcludeStandard -ExcludePrint -ExcludeIPC # exclude default shares
Invoke-ShareFinder -Verbose -ExcludeStandard -ExcludePrint -ExcludeIPC # exclude default shares 
```

Find sensitive files on computers in the domain (`PowerView`):

```powershell
Invoke-FileFinder -Verbose
```

Get all file-servers of the domain (`PowerView`):

```powershell
Get-NetFileServer
```

Get list of GPO in current domain

```powershell
#PowerView
Get-NetGPO

#AD Module
Get-GPO -All
Get-GPOReport -ReportType Html -Path <absolute output path>
```

Get list of GPOs applied to a computer (deprecated):

```powershell
# PowerView
Get-NetGPO -ComputerName <computer name> 
```

Get list of permissions associated to a GPO:

```powershell
# AD Module
Get-GPPermission -Name "<gpo name>" -All
```

Get list of GPO restricted groups:

```powershell
# PowerView
Get-NetGPOGroup
```

Get users which are in a local group of a machine using GPO restricted groups:

```powershell
# PowerView
Find-GPOComputerAdmin -ComputerName <computer name>
```

Get machines where the given user is member of a specific GPO restricted group:

```powershell
# PowerView
Find-GPOLocation -Identity <username> -Verbose
```

Get OUs in a domain:

```powershell
# PowerView
Get-NetOU

# AD Module
Get-ADOrganizationalUnit -Filter * -Properties *
```

Get GPO applied on an OU:

```powershell
# PowerView
Get-NetGPO -Identity "{<gplink attribute's CN part from Get-NetOU>}"

# AD Module
Get-GPO -Guid "<gPLink attributes's CN part from Get-ADOrganizationalUnit>"
```

Enumerate ACLs :

```powershell
# PowerView
Get-ObjectAcl -ResolveGUIDs # get all
Get-ObjectAcl -Identity <username or group>  -ResolveGUIDs # by username or group
Get-ObjectAcl -ADSpath "LDAP://<Object DN>" -ResolveGUIDs -Verbose
Get-PathAcl -Path "<path>"
Invoke-ACLScanner -ResolveGUIDs # Look for intersing ACEs

# AD Module
(Get-Acl 'AD:\<Object DN>').Access
```

Get details about a forest:

```powershell
# PowerView
Get-NetForest
Get-NetForest -Identity <forest name>

# AD Module
Get-ADForest
Get-ADForest -Identity <forest name>
```

Get all domains in a forest:

```powershell
# PowerView
Get-NetForestDomain
Get-NetForestDomain -Forest <forest name>
Get-NetForestTrust
Get-NetForestTrust -Forest <forest domain>

# AD Module
(Get-ADForest).Domains
Get-ADTrust -Filter 'msDS-TrustForestTrustInfo -ne "$null"'
```

Enumerate domains and forests trusts:

```powershell
# PowerView
Get-NetDomainTrust
Get-NetDomainTrust -Domain <domain>

# AD Module
Get-ADTrust -Filter *
```

Get all global catalogs for a forest:

```powershell
# PowerView
Get-NetForestCatalog
Get-NetForestCatalog -Forest <forest name>

# AD Module
(Get-ADForest).GlobalCatalogs 
```

Get all local users that haven't password:

```powershell
Get-WmiObject -Class Win32_UserAccount -Filter "LocalAccount=True" | Select Name, PasswordRequired | where -Property PasswordRequired -NE True
```

Get PowerShell history:

```powershell
Get-Content $env:USERPROFILE\AppData\Roaming\Microsoft\Windows\PowerShell\PSReadline\ConsoleHost_history.txt
```


### Using .NET classes

Use .NET classes to enumerate domains:

```powershell
$ADClass = [System.DirectoryServices.ActiveDirectory.Domain]
$ADClass::GetCurrentDomain()
```

References:

- [PowerView Docs](https://powersploit.readthedocs.io/en/latest/Recon/)

### WMI Enumeration

Enumerate computers on which the current user has *local administrator* privileges:

```powershell
$pcs = Get-WmiObject -Namespace root\directory\ldap -Class ds_computer | select -ExpandProperty ds_cn
foreach ($pc in $pcs) {
    (Get-WmiObject -Class win32_computersystem -ComputerName $pc -ErrorAction silentlycontinue).name
}
```

Finding the domain name:

```powershell
Get-WmiObject -Namespace root\directory\ldap -Class ds_domain | select ds_dc, ds_distinguishedname, pscomputername
```

Getting the domain policy:

```powershell
Get-WmiObject -Namespace root\directory\ldap -Class ds_domain | select ds_lockoutduration, ds_lockoutobservationwindow, ds_lockoutthreshold, ds_maxpwdage, ds_minpwdage, ds_minpwdlength, ds_pwdhistorylength, ds_pwdproperties
```

\*Note: All the timestamps in the above output are stored as negative “filetimes”, i.e. represented as negative integers of 100 nanosecond timeslices. 

- Divide those values by *-600000000* to obtain the amount of minutes.

Finding workstations and the domain controller:

```powershell
Get-WmiObject -Namespace root\directory\ldap -Class ds_computer | where { $_.ds_useraccountcontrol -match <user type constant>} | select ds_cn, ds_dnshostname, ds_operatingsystem, ds_lastlogon, ds_pwdlastset
```

where `<user type constant>` is a User Account Control (UAC) constant mapped as follows:

| User Type          | Hex Value | Constants |
| ------------------ | --------- | --------- |
| Normal User        | 0x200     | 512       |
| Workstation/Server | 0x1000    | 4096      |
| Domain Controller  | 0x82000   | 532480    |

Finding users:

```powershell
Get-WmiObject -Class win32_useraccount | select name, domain, accounttype
```

It's possible to filter by `AccountType` property with the following contants:

| Account Type                | Identifier                     | Constant |
| --------------------------- | ------------------------------ | -------- |
| Temporary Duplicate Account | `UF_TEMP_DUPLICATE_ACCOUNT`    | 256      |
| Normal Account              | `UF_NORMAL_ACCOUNT`            | 512      |
| Interdomain Trust Account   | `UF_INTERDOMAIN_TRUST_ACCOUNT` | 2048     |
| Workstation Trust Account   | `UF_WORKSTATION_TRUST_ACCOUNT` | 4096     |
| Server Trust Account        | `UF_SERVER_TRUST_ACCOUNT`      | 8192     |

Example:

```powershell
Get-WmiObject -Class win32_useraccount -Filter 'accounttype=512' | select name, domain, accounttype
```

Filter users by domain:

```powershell
Get-WmiObject -Class win32_useraccount -Filter 'domain="<domain name>"' | select caption
```

Enumerating currently logged-on users:

```powershell
Get-WmiObject -Class win32_loggedonuser | foreach {[wmi]$_.antecedent}
```

Enumerating groups for a domain:

```powershell
Get-WmiObject -Class win32_groupindomain | foreach {[wmi]$_.partcomponent}
```

Enumerating group memberships:

```powershell
Get-WmiObject -Class win32_groupuser | where { $_.groupcomponent -match '<goup name>' } | foreach {[wmi]$_.partcomponent}
```

Enumerate all the machines in the domain:

```powershell
Get-WmiObject -Namespace root\directory\ldap -Class ds_computer | select ds_cn
```

Enumerate antivirus on workstations:

```powershell
Get-WmiObject -Namespace root\securitycenter2 -Class antivirusproduct # see note below
Get-CimInstance -Namespace root/SecurityCenter2 -ClassName AntivirusProduct # see note below
Get-Service WinDefend # Check for windows defender
Get-Service | Where-Object { $_.DisplayName -like "*Defend*" -or $_.DisplayName -like "*McAfee*" -or $_.DisplayName -like "*Symantec*" -or $_.DisplayName -like "*Kaspersky*" }
Get-Process | Where-Object { $_.ProcessName -like "*McShield*" -or $_.ProcessName -like "*avp*" }
```

\*Note: these commands would not work with Windows Server 2019

## Linux Enumeration

Get domain information with `adcli`:

```shell
adcli info <domain>
```

## BloodHound/Sharphound

Collect information for `Bloodhound`:

```shell
# Using exe
Sharphound.exe --CollectionMethods <Methods> --Domain <domain> --ExcludeDCs

# Using ps1
. ./Sharphound.ps1
Invoke-BloodHound -CollectionMethods <Methods> -Domain <domain> -ExcludeDCs
```

Where:

- **CollectionMethods**: Determines what kind of data `sharphound` would collect. The most common options are Default or All. Also, since `sharphound` caches information, once the first run has been completed, you can only use the Session collection method to retrieve new user sessions to speed up the process.
- **Domain** - The domain we want to enumerate. In some instances, you may want to enumerate a parent or other domain that has trust with your existing domain. You can tell Sharphound which domain should be enumerated by altering this parameter.
- **ExcludeDCs** -This will instruct `sharphound` not to touch domain controllers, which reduces the likelihood that the `sharphound` run will raise an alert.

\*Note 1: `Sharphound.ps1` is less likely to be blocked by AVs.
\*Note 2: When running `Sharphound.ps1` from memory, better specify the output directory with the `-OutputDirectory` parameter.

Collect information for `Bloodhound` remotely with [BloodHound.py Ingestor](https://github.com/dirkjanm/BloodHound.py/tree/bloodhound-ce):

```shell
bloodhound-ce-python --zip -c <Methods> -d <target domain> -u <user>@<domain> -p <password> -dc <target DC> [-ns <DNS server>]
```

References:

- [Sharphound](https://github.com/BloodHoundAD/SharpHound)

### Interesting BloodHound Queries

Cool reference [here](https://hausec.com/2019/09/09/bloodhound-cypher-cheatsheet/).

Find instances where a computer has the "AdminTo" relationship over another computer:

```
MATCH p=(c1:Computer)-[r1:MemberOf*1..]->(g:Group)-[r2:AdminTo]->(n:Computer) RETURN p
```

Find users and groups ACLs on every node:

```cypher
MATCH p=(u:User)-[r1]->(n) WHERE r1.isacl=true RETURN p


// Might be too complex
MATCH p=(u:Group)-[r1]->(n) WHERE r1.isacl=true RETURN p

// Excluding administrative groups which might not be too interesting
MATCH p=(u:Group)-[r1]->(n)WHERE not (u.name contains "DOMAIN ADMIN") and not (u.name contains "KEY ADMINS") and not (u.name contains "ACCOUNT OPERATORS") and not (u.name contains "ENTERPRISE ADMINS") and not (u.name contains "ENTERPRISE KEY ADMINS")  and not (u.name contains "ADMINISTRATORS") and r1.isacl=true RETURN p
```

Find users and groups ACLs on every user:

```cypher
MATCH p=(u:User)-[r1]->(n:User) WHERE r1.isacl=true RETURN p


// Might be too complex
MATCH p=(u:Group)-[r1]->(n:User) WHERE r1.isacl=true RETURN p

// Excluding administrative groups which might not be too interesting
MATCH p=(u:Group)-[r1]->(n:User) WHERE not (u.name contains "DOMAIN ADMIN") and not (u.name contains "KEY ADMINS") and not (u.name contains "ACCOUNT OPERATORS") and not (u.name contains "ENTERPRISE ADMINS") and not (u.name contains "ENTERPRISE KEY ADMINS")  and not (u.name contains "ADMINISTRATORS") and r1.isacl=true RETURN p
```

Find users and groups ACLs on every group:

```cypher
MATCH p=(u:User)-[r1]->(n:Group) WHERE r1.isacl=true RETURN p


// Might be too complex
MATCH p=(u:Group)-[r1]->(n:Group) WHERE r1.isacl=true RETURN p

// Excluding administrative groups which might not be too interesting
MATCH p=(u:Group)-[r1]->(n:User) WHERE not (u.name contains "DOMAIN ADMIN") and not (u.name contains "KEY ADMINS") and not (u.name contains "ACCOUNT OPERATORS") and not (u.name contains "ENTERPRISE ADMINS") and not (u.name contains "ENTERPRISE KEY ADMINS")  and not (u.name contains "ADMINISTRATORS") and r1.isacl=true RETURN p
```

Find all users and groups that can RDP to a machine:

```cypher
MATCH p=(m:User)-[:CanRDP]->(c:Computer) RETURN p
MATCH p=(m:Group)-[:CanRDP]->(c:Computer) RETURN p
```

Find all users and groups that can read LAPS password:

```cypher
MATCH p=(m:User)-[:ReadLAPSPassword]->(c:Computer) RETURN p
MATCH p=(m:Group)-[:ReadLAPSPassword]->(c:Computer) RETURN p
```

Find all users and groups with SQL admin privileges:

```cypher
MATCH p=(m:User)-[:SQLAdmin]->(c:Computer) RETURN p
MATCH p=(m:Group)-[:SQLAdmin]->(c:Computer) RETURN p
```

## Hints

- When enumerating users, take a look to `pwdlastset` and `badpwdcount` properties; often, blue teams create **decoy users** which are deliberately made "desirable" for attackers in order to detect them. These users are monitored but can be spotted by looking at those attributes:
	- `pwdlastset` is really old i.e. the password has not been changed for a long time which is really unlikely in a enterprise network configuration.
	- `badpwdcount` is set to 0 i.e. the user has never inserted a wrong password which is really unlikely for a real user
- Quite often cleartext password are store in the `Description` property for a user. This is generally true for those users that are shared, for example, between help desk operators.
- Target for users belonging to **enteprise adminstrators** groups; these groups can be found only on the DC of a forest's root.

## Defense

Hardening can be done on the DC (or other machines) to contain the information provided by the queried machine.

By default, whenever a users performs a domain authentication, it gets assigned with the **Authenticated Users** identity (or security principal) - see [there](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-special-identities-groups#authenticated-users).

- This identity allows access to shared resources within the domain, such as files in a shared folder that should be accessible to all the workers in the organization. Membership is controlled by the operating system.

**Netcease** is a script which changes permissions on the NetSessionEnum
method by removing permission for Authenticated Users group.

- This fails many of the attacker's session enumeration and hence user hunting capabilities.

**SAMRi10** hardens Windows 10 and Server 2016 against enumeration using **SAM Remote (SAMR)** protocol, generally used by `net.exe`.