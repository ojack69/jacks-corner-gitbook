# External Enumeration

Enumerate DC ip by querying DNS server:

```shell
nslookup -type=srv _ldap._tcp.dc._msdcs.<domain> <dns server>
```

Enumerate computers:

```shell
impacket-GetADComputers username[:password]@target
```

Enumerate users remotely:

```shell
# NetExec - anonymously
nxc smb <target host/network> --users

# NetExec - authenticated
nxc smb <target host/network> -u <username> -p <password> --users
nxc ldap <target host/network> -u <username> -p <password> --users

# rpcclient - anonymously
rpcclient -U "<domain>\\" <dc ip> -N
$> enumdomusers

# nmap - using a wordlist (OSINT)*
nmap -p 88 --script=krb5-enum-users --script-args="krb5-enum-users.realm='<root domain>',userdb=<username wordlist>" <root dc ip>
```

\***Note**: as referred [here](https://nmap.org/nsedoc/scripts/krb5-enum-users.html), this method will not increase `badpwdcount` since it's not performing a logon but it's using the `KRB5KDC_ERR_C_PRINCIPAL_UNKNOWN` Kerberos' error code to determine if the username is invalid.

Bruteforce users remotely with [kerbrute](https://github.com/ropnop/kerbrute):

```
kerbrute userenum --dc <domain controller> -d <domain> <wordlist>
```

Enumerate users remotely:

```shell
# rpcclient - anonymously
rpcclient -U "<domain>\\" <dc ip> -N
$> enumdomuser
$> queryuser <user RID>

# nxc - anonymously
nxc smb <dc ip> -u "" -p "" -d "<domain>" --users
```

Enumerate groups remotely:

```shell
# rpcclient - anonymously
rpcclient -U "<domain>\\" <dc ip> -N
$> enumdomgroups

# nxc - anonymously
nxc smb <dc ip> -u "" -p "" -d "<domain>" --groups

# NetExec - authenticated
nxc smb <target host/network> -u <username> -p <password> --groups
nxc ldap <target host/network> -u <username> -p <password> --groups
```

Enumerate groups memberships remoteley:

```shell
# All users
net rpc group members 'Domain Users' -W '<domain>' -I '<dc ip>' -U '%'

# Specific group
net rpc group members '<group>' -W '<domain>' -I '<dc ip>' -U '%'
```

Enumerate password policy:

```shell
# NetExec - anonymously
nxc smb <target host/network> --pass-pol

# NetExec - authenticated
nxc smb <target host/network> -u <username> -p <password> --pass-pol
```

Enumerate users trusted for delegation:

```shell
nxc ldap <target host/network> -u <username> -p <password> --trusted-for-delegation
```

Enumerate users with password not required:

```shell
nxc ldap <target host/network> -u <username> -p <password> --password-not-required
```

Enumerate shares:

```shell
# NetExec - anonymously
nxc smb <target host/network> -u 'anonymous' -p '' --shares

# NetExec - authenticated
nxc smb <target host/network> -u <username> -p <password> --shares
```

Enumerate Domain SID:

```shell
nxc ldap <target host/network> -u <username> -p <password> --get-sid
```

Enumerate users, groups, group memberships, password policy, shares, etc with `enum4linux`:

```
enum4linux <target host>
```


Use `ldapsearch` to run queries against a DC:

```shell
ldapsearch -H ldap://<dc ip> -D "<user>@<domain FQDN>" -w <password> -b '<base DN>' '<query>'
```

**Note**: `baseDN` for `this.domain.local` is `DC=this, DC=domain, DC=local`

Use `netexec` to run queries against a DC:

```shell
nxc ldap <target host/network> -u <username> -p <password> --query <query> <filter>
```

**Note**: `<filter>` is the list of attributes to retrieve; empty for all.

Common LDAP queries for Active Directory Pentesting (source [here - no more accessible](https://podalirius.net/en/articles/useful-ldap-queries-for-windows-active-directory-pentesting/) ):

```ldap
# List all users
(&(objectCategory=person)(objectClass=user))

# List of all kerberoastables users
(&(objectClass=user)(servicePrincipalName=*)(!(cn=krbtgt))(!(userAccountControl:1.2.840.113556.1.4.803:=2)))

# List of all asrep-roastables users
(&(objectClass=user)(userAccountControl:1.2.840.113556.1.4.803:=4194304))

# Find all Users that need to change password on next login
(&(objectCategory=user)(pwdLastSet=0))

# Find all Users that are almost Locked-Out
(&(objectCategory=user)(badPwdCount>=4))

# Find all Users with *pass* or *pwd* in their description
(&(objectCategory=user)(|(description=*pass*)(description=*pwd*)))

# List of all users protected by adminCount
(&(objectCategory=user)(adminCount=1))

# List all groups
(objectCategory=group)

# List of all groups protected by adminCount
(&(objectCategory=group)(adminCount=1))

# Listing all servicePrincipalName
(servicePrincipalName=*)

# Listing specific services from their servicePrincipalName
(servicePrincipalName=http/*)
(servicePrincipalName=ldap/*)
(servicePrincipalName=kadmin/*)
(servicePrincipalName=mssqlsvc/*)

# Listing all computers with a given Operating System
(&(objectCategory=Computer)(operatingSystem=<OS version>*))

# Find all Workstations
(sAMAccountType=805306369)

# Find all computers having a KeyCredentialLink
(&(objectClass=computer)(msDS-KeyCredentialLink=*))

# Find all computers having an Obsolete OS
(&(objectCategory=Computer)(|(operatingSystem=Windows 2000*)(operatingSystem=Windows Vista*)(operatingSystem=Windows XP*)(operatingSystem=Windows 7*)(operatingSystem=Windows 8*)(operatingSystem=Windows Server 200*)(operatingSystem=Windows Server 2012*)))
```
