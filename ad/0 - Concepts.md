# Concepts

Active Directory (AD) is a centralized directory service designed for managing Windows networks. It maintains a comprehensive database of network objects, facilitating the configuration of necessary settings.️

## Domain Controllers

A domain controller is a server with the AD DS server role:

- Hosts a copy of the **AD DS Data Store**
- Provides authentication and authorization services
- Replicates updates to other domain controllers in the **domain** or **forest**
- Allows administrative access to manage user accounts and network resources

## AD DS Data Store

The **AD DS Data Store** contains the database files and processes that store and manage information for users, services and applications such as users, objects, groups, password hashes, etc.:

- Consists into the `Ntds.dit` file
- It's stored by default in the `%SystemRoot%\NTDS` folder on all domain controllers 
- Is accessible only through domain controller processes and protocols or Administrator users

## AD DS Schema

The AD DS Schema defines every type of object that can be stored in the AD and enforces rules regarding object creation and configuration.

## Domains

Domains are used to group and manage object in an organization:

- Defines an administrative boundary for applying policies to group of objects.
- Defines a replication boundary for replication data between domain controllers.
- Defines an authentication and authorization boundary that provides a way to limit the scope of access to resources.

## Trees

Trees are a group of domains organized in a hierarchy, identifying parent and child domain. All domains in the tree:

- Share the namespace with the parent domain.
- Can have additional child domains.
- By default, they create a **two-way transitive trust with other domains*.

## Forests

A forest is a collection of one or more domain trees:

- Forests share a common schema.
- Forests share a common configuration partition.
- Forests share a common **Global Catalog (GC)** to enable searching.
- Forests **enable trusts between all the domains in the forest**.
- Forests share the Enterprise Admins and Schema Admins groups.

The **Global Catalog** is a feature of Active Directory (AD) that allows a domain controller (DC) to provide information on any object in the forest, It's used to locate objects outside its domain is beyond its scope.

- Domain controllers with the global catalog feature enabled are referred to as **global catalog servers**.

## Organizational Units (OUs)

Organizational Units are containers defined in a domain for users, groups, computers and other OUs. They're used to:

- Represent an organization hierarchically and logically.
- Manage a collection of objects in a consistent way.
- Delegate permissions to administer groups of objects.
- Apply Policies.

## Trusts

Trusts provide a mechanism for user to gain access to resources in another domain. 

There are two type of trusts:

- **Directional**: The trust direction flows from a *trusting domain* A to a *trusted domain* B. A trusts B and B can access A's resources (**One-way trust**). The trust can also be bi-directional (**Two-way-trust**) i.e. B trusts A and A can access B's resources. 
- **Transitive**: The trust relationship is extended to include other trusted domain beyond a two-domain trust. If a domain B trusts A and C trusts B, then C trusts A.
	- It's possible to define **Shortcut Trusts**, a direct trust between two domain that are transitively trusting each other via many other domains transitive trusts relationships to reduce access times in complex trust scenarios.

![ad-trust-relations](../images/ad/active-directory/ad-trust-relations.png)

Trust can be **automatic** in the same forest:

- All parent-child domains trust each other (is always two-way transitive).
- All domains in a forest trust all other domains in the forest (is always two-way transitive).

Instead, trusts across forests boundaries need to be explicitly established with **External Trusts** between two domains in different forests, when forests don't have a trust relationship:

- Can be one-way or two-way and is nontransitive.

It's possible to establish trusts between two forests (their root domains) with a **Forest Trust**:

- Can only be created between two forests and can't be implicitly extended to a third forest-
- Can be one-way or two-way and transitive (**domain-to-domain, not forest-to-forest!**) or nontransitive.


![ad-forest-trusts](../images/ad/active-directory/ad-forest-trusts.png)

Trust relationships i represented by a **Trusted Domain Objects (TDOs)** in a domain.

## Objects

An object is anything that can be present in an OU or domain:

- **User**: enables network resource access for a user. Users are alos known as **security principals**, meaning that they can be authenticated by the domain and can be assigned privileges over **resources** like files or printers. Generally, a security principal is an object that can act upon resources in the network. **Users can be people or services**.
- **InetOrgPerson**: similar to a user account; used for compatibility with other directory services.
- **Contacts**: used to assign e-mail addresses to external users. Does not provide network access.
- **Security Groups**: used to simplify administration of access control. Security Groups are also considered security principals and, therefore, can have privileges over resources on the network. [Reference to existing groups](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-groups)\*. **Groups can be member of other groups**.
- **Computers**: enable authentication and auditing of computer access to resources. Machines are also considered "security principals" and are assigned an account just as any regular user. This account has somewhat limited rights within the domain itself. The machine accounts themselves are **local administrators** on the assigned computer, they are generally not supposed to be accessed by anyone except the computer itself, but as with any other account, if you have the password, you can use it to log in.
	- Machine Account passwords are automatically rotated out and are generally comprised of 120 random characters.
	- They follow a specific naming scheme: the machine account name is the computer's name followed by a dollar sign (ex: for a machine named *DC01* there's the account *DC01$*). 
- **Printers**: used to simplify the process of locating and connecting to printers.
- **Shared Folders**: enables users to search for a shared folders based on properties.

Each object has a SID which uniquely identifies it in the domain; the SID is generally structured as follows:

- `S-<Revision level>-<Domain Identifier>-<Object ID (Relative Identifier)>`

Built-in object can be found [here](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-identifiers#well-known-sids).

**Note**: the difference between OUs and security groups is that the first are used to **apply policies to users and computers** whilst the latter is used to **grant permissions over resources**. A user or computer can belong to only one OU at a time whilst can be part of many security groups.

### Protected Account and Groups

**Protected accounts and groups** are special objects where permissions are set and enforced via an automatic process that ensures the permissions on the objects remain consistent. These permissions remain even if you move the objects to different locations in Active Directory. If a protected object's permissions are modified, existing processes ensure that permissions are returned to their defaults quickly.

The following security accounts and groups are protected in Active Directory Domain Services:

- Account Operators
- Administrator
- Administrators
- Backup Operators
- Domain Admins
- Domain Controllers
- Enterprise Admins
- Enterprise Key Admins
- Key Admins
- Krbtgt
- Print Operators
- Read-only Domain Controllers
- Replicator
- Schema Admins
- Server Operators

 Following some Protected Groups, besides *Domain Admins*, *Enterprise Admin* and *Built-in Admins*, that are generally targeted due their capabilities:

- **Account Operators**: **cannot** modify the membership for *Domain Admins*, *Enterprise Admin* and *Built-in Admins* but **can** modify the membership of nested group within these.
- **Backup Operators**: can backup a GPO, edit it in order to add SID of a controlled account to a privileged group and then restore to apply the updates.
- **Server Oeprators**: can run a command as system (using the disabled Browser service)
- **Print Operators**: can copy `Ntds.dit` backup, load device drivers.

See [AdminSDHolder](#adminsdholder).
## Group Policy Objects (GPO)

**Group Policy Objects (GPO)** are a collection of settings that can be applied to OUs. GPOs can contain policies aimed at either users or computers.

GPOs are distributed to the network via a network share called `SYSVOL`, stored in the DC.
All users in a domain should typically have access to this share over the network to sync their GPOs periodically. The SYSVOL share points by default to the `C:\Windows\SYSVOL\sysvol\` directory on each of the DCs in our network.

Once a change has been made to any GPOs, it might take up to 2 hours for computers to catch up. Alternatively, it's possible to force the sync with the following command:

```powershell
gpupdate /force
```

In GPO can be set a **restricted group**; these allow an administrator to define the following two properties for security-sensitive (restricted) groups:

- **Members**: defines who should and shouldn't belong to the restricted group.
- **Member Of**: specifies which other groups the restricted group should belong to.

Restricted groups are used to manage local group memberships of Windows workstations and servers from on a central way.

## Access Control Lists

In the access control model used by AD there are two main entities:

- **Access Tokens**: defines the security context for a process; contains the identity of its principal (a user or a group) and privileges associated to that principal.
- **Security Descriptors**: are data structure associated  ton an AD object that define its access control. It contains: 
	- the SID of the object owner.
	- a **Discretionary ACL (DACL)** containing the list of permissions that an access token must have to access the object.
	- a **System ACL (SACL)** that allows administrators to log attempts to access a secured object, defining the audit policy for that object.

Whenever a process wants to access an object into AD, it presents its **Access Token**. The access to this object is granted or not depending on its **Security Descriptor**.

An **Access Control List (ACL)** consists into a list of **Access Control Entries (ACE)**, each of which corresponds to individual permission or audits access. 
## Kerberos Authentication

**Kerberos** authentication is the default authentication protocol for any recent version of Windows. Users who log into a service using Kerberos will be assigned tickets.
Users with tickets can present them to a service to demonstrate they have already authenticated into the network before and are therefore enabled to use it.

The Kerberos authentication flow is the following:

1. The user sends its username and a timestamp (encrypted with a symmetric key - derived from the user password) in a `Authentication Service Request (AS_REQ)`, to the `Authentication Server (AS)`, a component of the `Key Distribution Center (KDC)`, generally installed on the DC.
2. If the credentials and the timestamp are successfully verified by the `AS` by using the user password  (stored in the `AS`), it will return the followings in an  `Authentication Server Reply (AS_REP)`:
	-  `Ticket Granting Ticket`: ticket that will be used by the user to request tickets to access specific services. It's encrypted with a key derived from  the `krbtgt` service account's password and therefore other users than `krbtgt` can't access its content.
	- `Session Key`: It's a symmetric key encrypted with a key derived from the user password. It's also contained in the `TGT`.
3. To access some service, the users contacts the `KDC`'s `Ticket Granting Service (TGS)` component, in charge of generating `Service Tickets (ST)`, tickets that are used to access the requested service. This is done with a `Ticket Granting Server Request (TGS-REQ)`, containing the followings:
	- Username and timestamp encrypted with the session key.
	- The `TGT`.
	- The `Service Principal Name (SPN)` identifying the resource that the user is trying to access
4.  The `TGS` then will check if the requested resource exists in the realm, decrypt the `TGT` and extract the session key from it in order to decrypt and validate the username and the timestamp. If everything checks out, the `TGS` will respond with a `Ticket Granting Server Reply (TGS-REP)`, containing the followings:
	- `Service Ticket (ST)`: Ticket encrypted with a key derived from the `Service Owner Hash`, a service account used to authenticate against the requested service.
	- `Service Session Key`: It's a symmetric key encrypted using the `Session Key`. It's also contained in the `ST`.
5. The user sends the `ST` along with the username and a timestamp encrypted with the `Service Session Key` to the request service application server in `Application Request (AP-REQ)`.
	1. \[Optional] - The application server passes the `Privilege Attribute Certificate (PAC)`, a Microsoft-specific authorization data present in the authorization data field of a ticket containing several logical components, including group membership data for authorization, alternate credentials for non-Kerberos authentication protocols, and policy control information for supporting interactive logon, to the `DC` in order to validate it (`KERB_VERIFY_PAC`).
	2. \[Optional] - After verifying the `PAC`, the `DC` returns a RPC status code depending on the outcome of the validation.
6. The application server decrypts the `ST` with its secret key (that is derived from the `Service Owner Hash`) and obtains the `Service Session Key` that uses to decrypt and validate the encrypted username and timestamp. If everything checks out, the user is granted to access the service with an `Application Server Reply (AP-REP)`.

**Kerberos Authentication Flow**

![kerberos-auth-flow](../images/ad/active-directory/kerberos-auth-flow.png)

Flow Summary:

1. User -> AS-REQ -> AS
2. AS -> AS-REP (TGT + Session Key) -> User
3. User -> TGS-REQ (TGT + SPN) -> TGS
4. TGS -> TGS-REP (ST + Service Session Key) -> User
5. User -> AS-REQ (ST) -> Service
6. Service -> AS-REP -> User

Key derived from user's account password in step *AS_REQ* is generated with one of the following algorithms:

- DES (default)
- RC4 (when using RC4, the key will be equal to the NTLM hash of the account's password)
- AES128
- AES256


**Note1**: The KDC is composed by the AS and the TGS.
**Note2**: The **ST** is more commonly referred as **TGS**.

**PAC Validation flow**

![kerberos-pac-validation](../images/ad/active-directory/kerberos-pac-validation.png)

PAC validation is generally disabled by default.



### Service Principal Name (SPN)

An SPN is a unique identifier for a service on a network that uses Kerberos authentication. It consists of a service class, a host name, and sometimes a port. It's possible to register an SPN as follows:

```powershell
Setspn -s <service-class>/<computer-name>.<domain-name> <domain-user-account>
```
 
On a network that uses Kerberos authentication, a SPN for the server must be registered under either a built-in computer account (such as *NetworkService* or *LocalSystem*) or user account. SPNs are registered for built-in accounts automatically whilst are to be manually registered for domain user accounts.

## NetNTLM Authentication

### LM vs NTLM vs Net-NTLMv1 vs Net-NTLMv2

**LM-hashes** is the oldest password storage used by Windows, obtainable, if still available, from the SAM database on a Windows system, or the NTDS database on the Domain Controller. LM was turned off by default starting in Windows Vista/Server 2008.

The algorithm is the following:

```
1. Convert all lower case to upper case  
2. Pad password to 14 characters with NULL characters  
3. Split the password to two 7 character chunks  
4. Create two DES keys from each 7 character chunk  
5. DES encrypt the string "KGS!@#$%" with these two chunks  
6. Concatenate the two DES encrypted strings. This is the LM hash.
```

**NTLM (or NTHash)** is used to store password hashs in modern Windows systems. It's obtainable by dumping the *SAM database* or the *NTDS* from a DC, using `Mimikatz`, etc.

The algorithm is the following:

```
MD4(UTF-16-LE(password))
```

**NetNTLMv1** is an authentication protocol that uses *NTLM* and *LM* in a challenge/response between the server and the client. Can be captured with the `responder` tool.

**NetNTLMv2** is an improved version of the previous protocol. Can be captured with the `responder` tool.

**Note**: NetNTLM is often referred to as "*Windows Authentication*".

### Authentication Flow

Following the authentication flow for the **NetNTLMv2**:

1. The client sends an authentication request to the server they want to access.
2. The server generates a random number and sends it as a challenge to the client.
3. The client combines their NTLM password hash with the challenge (and other known data) to generate a response to the challenge and sends it back to the server for verification.
4. The server forwards the challenge and the response to the Domain Controller for verification.
5. The domain controller uses the challenge to recalculate the response and compares it to the original response sent by the client. If they both match, the client is authenticated; otherwise, access is denied. The authentication result is sent back to the server.
6. The server forwards the authentication result to the client.

![NTLM-authentication-flow](../images/ad/active-directory/NTLM-authentication-flow.png)

The user's password (or hash) is never transmitted through the network for security.

**Note:** The described process applies when using a **domain account**. If a local account is used, the server can verify the response to the challenge itself without requiring interaction with the domain controller since it has the password hash stored locally on its SAM.

## LSASS Process

**Local Security Authority Server Service (LSASS)** is a Windows process that handles the operating system security policy and enforces it on a system. It verifies logged in accounts and ensures passwords, hashes, and Kerberos tickets. Windows system stores credentials in the LSASS process to enable users to access network resources, such as file shares, SharePoint sites, and other network services, without entering credentials every time a user connects.
