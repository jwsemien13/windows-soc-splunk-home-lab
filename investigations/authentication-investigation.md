# Authentication Investigation

## Objective

Investigate Windows authentication events to determine whether failed and successful logons represented suspicious activity.

## Investigation 1 — Event ID 4625

Event ID 4625 was identified involving the Administrator account.

Source IP:
127.0.0.1

Logon Type:
7

Result:
Failed authentication

Assessment:
Likely benign within the controlled lab environment because the authentication originated from localhost and was associated with workstation unlock activity.

## Investigation 2 — Event ID 4624

Event ID 4624 was identified involving the Windows Server computer account.

Logon Type:
5

Source:
127.0.0.1

Assessment:
Likely normal Windows service activity.

## Investigation 3 — Administrator Correlation

A failed authentication involving Administrator was followed approximately 22 seconds later by a successful authentication.

The events were correlated using:

- Account
- Source IP
- Timestamp
- Logon Type
- Workstation

The activity was assessed as likely benign because it originated from the local system within the controlled lab environment.

## Conclusion

The investigation demonstrated how Windows authentication events can be collected in Splunk and correlated to distinguish potentially suspicious activity from expected administrative behavior.
