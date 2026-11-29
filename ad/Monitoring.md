# Monitoring

Interesting Windows Events to monitor:

| ID   | Description                                                                                                    | Attacks                      |
| ---- | -------------------------------------------------------------------------------------------------------------- | ---------------------------- |
| 4624 | Account Logon                                                                                                  | Golden Ticket, Silver Ticket |
| 4672 | Admin Logon                                                                                                    | Golden Ticket, Silver Ticket |
| 4634 | Account Logoff                                                                                                 | Silver Ticket                |
| 7045 | New Service Installed                                                                                          | Skeleton Key                 |
| 4673 | Sensitive privileges used (eg., **SeSystemtimePrivilege**, **SeCreateGlobalPrivilege**, or **SeTcbPrivilege**) | Skeleton Key                 |
| 4611 | A trusted logon process has been registered with the Local Security Authority                                  | Skeleton Key                 |
| 4657 | Changes to HKLM:\System\CurrentControlSet\Control\Lsa\ DsrmAdminLogonBehavior                                  | DSRM                         |
| 4657 | Changes to HKLM:\System\CurrentControlSet\Control\Lsa\SecurityPackages                                         | SSP attacks                  |
| 4769 | A Kerberos ticket was requested                                                                                | Kerberoasting                |
| 4662 | An operation was performed on an object                                                                        | ACL Attacks                  |
| 5136 | A directory service object was modified                                                                        | ACL Attacks                  |
| 4670 | Permissions on an object were changed                                                                          | ACL Attacks                  |

