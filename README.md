# incident_report

Incident date: October 17, 2025.
Report date: November 4, 2025.

A successful phishing attack against a remote employee led to credential harvesting. The incident was contained within one hour, with no further compromise detected. 

---

SUMMARY 

On October 17, 2025, a successful phishing attack was executed against a remote employee originated from a compromised trusted business account, leading to the potential compromise of corporate and personal credentials. The user received a deceptive email impersonating a trusted source and clicked a camouflaged URL. The response included forensic analysis, credential resets, MFA implementation, and a full system scan. No persistent malware was found.

---

TIMELINE

- 08:32: Employee asks for a document to the trusted third-party without knowing that its account was hacked.
- 09:47: Compromised third-party account sends the phishing email.
- 09:51: Employee clicks malicious link in Chorme but connection with server failed.
- 09:53: Employee clicks malicious link in Opera browser with its built-in VPN enabled in the USA; this time, the connection was successfull. 
- 11:00: Employee reports incident. Immediate containment initiated: the compromised PC is turned down.
- 11:00/11:40:  Forensic analysis of the malicious link conducted with CyberChef and VirusTotal. 
- 11:40: Compromised PC turned on but insolated on the network. Data from both compromised browser was completely removed.
- 11:40/12:00: Compromised PC analized with Sysmon tools and turned into Wazuh agent. 
- 12:00/13:00: Password reset and MFA implementation performed on compromised accounts. Browser extentions Malwarebytes Browser Guard, Ghostery and U-Block were installed into all browser on the PC.
- 13:00: PC returned to service.
- 20:00: System fully scanned with MS Security Malware Removal Tool.

---

ANALYSIS

Compromised Assets: Employee's PC.
Impact: 3 Corporate Google Accounts, 1 Personal Google Account, 2 Bank Accounts.

MITRE ATT&CK: 
- T1587.004 - Compromise Accounts: Email Accounts
- T1591.002 - Gather Victim Org Information: Business Relationships
- T1566.002 - Phishing: Spearphishing via Service
- T1036.005 - Masquerading: Match Legitimate Name or Location
- T1027 - Obfuscated Files or Information
- T1555.003 - Credentials from Password Store: Web Browsers

URL Analysis: The malicious URL was decoded using CyberChef, revealing a redirection-chain of 4 percentage-encoded URLs.
Indicators of Compromise: 
- VirusTotal confirmed that two URL embedden into the redirection-chain were indeed malicious.
- Windows Credential Vault was accessed at 09:53:53.
- No other evidence was found using Sysmon tools.

---

RESPOND AND RESCOVER

- Compromised passwords were reset following best practices using the password manager Proton Pass.
- Multi-Factor Authentication was enabled on all compromised accounts.
- All data on both compromised browser, Chrome and Opera, was completely wiped out.
- Browser extentions Malwarebytes Browser Guard, Ghostery and UBlock were installed into all browser on the PC.
- Windows Security Malware Removal Tool was used to fully scan the compromised PC and no malware was found.
- Recovered device was added as agent to a Wazuh home-server.

---

LESSONS LEARNED

- Security Awareness Training must be reinforce on identifying phishing attempts. 
- Credential Best Practices shall always be implemented.

---

EVIDENCE

- CyberChef Output: 

Malicious URL:
https://us-west-2.protection.sophos.com/?d=cisco.com&u=aHR0cHM6Ly9zZWN1cmUtd2ViLmNpc2NvLmNvbS8xYmlzeVdrQzRUU1hobDZKTk93UHVSYWpndmN1UmVWZ1VLSC1xeUpBLVV4N09NZGVkVjhWbFlqMDZwaHFCSTBxWjVmV0s1R0JjemRTVmtLbnpacldUMmhIaG93NVhXMllnMGhrWlBPRVFleVVnb3c3dHBlcjFKR2FJQjdjZHN2dFM3VVlaQWNXTGcwWXRIOU5NdW5LNjRCTElJeTdLbnRBSDhpLVp0SVBsMk44RnBTVGJ0dS16M0NLMDRBakRqRzJ3WWFkTDMxTmdDVDZEVGxOcjJBM1UwTGQ1TGdqYVh3djB1R3dkVnUxdGZHZnNDU0gxSlpMUURVaGw4cWp3ekxSZFllRGhjYnh0SHBnSE1GaHRJNnZKWUEwcC1mMmJxYzF6WHh6V0dJcVFEaXpsWTQwZGxrcFNVUHBEMUdTN3kxVzZVX0VoTVp2dEdaSk1Gek9zdG1SRHV5STkwYVVfM3hOSE5CcXlxeW9tYTFkWjhMc1puZjVOOG1FNGtzS0JsRlVnUzJvMzVRcWpqcDkzMk81QXltcnBTVVhhM2FUUk1ZWmwzX3dTbXVtNVE1Qnljam0zOGQtNGpQekhXWHlkMFVPc1Q0SFVNMFJuZkpsNm1zcmlkdTZCUW1OaGJrMEh4OTZLREgzWm1qSW1QeDQvaHR0cHMlM0ElMkYlMkZsaW5rLmVkZ2VwaWxvdC5jb20lMkZzJTJGNzgxMmNiMzIlMkZaUzhKUkFMSzEwNjFXendENkt3elRnJTNGdSUzRGh0dHBzJTNBJTJGJTJGbGlua3Byb3RlY3QuY3VkYXN2Yy5jb20lMkZ1cmwlM0ZhJTNEaHR0cHMlMjUyNTNhJTI1MjUyZiUyNTI1MmZtYXJjLWZlci5jb20uYnIlMjUyNTJmcGxjb2t3cmtzJTI1MjZjJTNERSUyNTJDMSUyNTJDLXNMeWJOUXVRSVAwbkpEOUZMUnBhS284RUdrNk5aRDdRN3ZYcHRDcW1HdjhXbWoyQmNUQXNVWENGN2RLcXRzSVVCb1hRMlNya1AyRzJMRU4xNm8teDRubTl5eG82TFhPTjJ6Q3VYY0pUaWNDUlVzVEM1WSUyNTJDJTI1MjZ0eXBvJTNEMQ==&i=NjIxZjgxYWU2MjZmOWExMjM5ZDdiNTNm&t=dlZJbmtDdUpDMmxaZ0JYZTdyZWVIZS9uYnl4NGV4VmxmWFRCZzAyRUE1bz0=&h=fa2d4bd4052a4ff98671d90fb905e359&s=AVNPUEhUT0NFTkNSWVBUSVZ3YnLng1KZthtLTblVFGNUJSyhxBtqarAmfefHgt9k4N7ZkpEQ9tFHPbWMZWxkyKU

Malicious URL decoded from Base64:
https://secure-web.cisco.com/1bisyWkC4TSXhl6JNOwPuRajgvcuReVgUKH-qyJA-Ux7OMdedV8VlYj06phqBI0qZ5fWK5GBczdSVkKnzZrWT2hHhow5XW2Yg0hkZPOEQeyUgow7tper1JGaIB7cdsvtS7UYZAcWLg0YtH9NMunK64BLIIy7KntAH8i-ZtIPl2N8FpSTbtu-z3CK04AjDjG2wYadL31NgCT6DTlNr2A3U0Ld5LgjaXwv0uGwdVu1tfGfsCSH1JZLQDUhl8qjwzLRdYeDhcbxtHpgHMFhtI6vJYA0p-f2bqc1zXxzWGIqQDizlY40dlkpSUPpD1GS7y1W6U_EhMZvtGZJMFzOstmRDuyI90aU_3xNHNBqyqyoma1dZ8LsZnf5N8mE4ksKBlFUgS2o35Qqjjp932O5AymrpSUXa3aTRMYZl3_wSmum5Q5Bycjm38d-4jPzHWXyd0UOsT4HUM0RnfJl6msridu6BQmNhbk0Hx96KDH3ZmjImPx4/https%3A%2F%2Flink.edgepilot.com%2Fs%2F7812cb32%2FZS8JRALK1061WzwD6KwzTg%3Fu%3Dhttps%3A%2F%2Flinkprotect.cudasvc.com%2Furl%3Fa%3Dhttps%25253a%25252f%25252fmarc-fer.com.br%25252fplcokwrks%2526c%3DE%252C1%252C-sLybNQuQIP0nJD9FLRpaKo8EGk6NZD7Q7vXptCqmGv8Wmj2BcTAsUXCF7dKqtsIUBoXQ2SrkP2G2LEN16o-x4nm9yxo6LXON2zCuXcJTicCRUsTC5Y%252C%2526typo%3D1c#cSc#fc#3Cv#S6kvVInkCuJC2lZgBXe7reeHe/nbyx4exVlfXTBg02EA5o= ÚÙÞw9Ù®ß:ïW}ÑöýÓ·çÛSOPHTOCENCRYPTIVwbrçR¶KM¹UcT%,¡Äjj°&}çÇßdàÞÙöÑG=µeldÈ¥

Malicious URL percentage-decoded:
https://secure-web.cisco.com/1bisyWkC4TSXhl6JNOwPuRajgvcuReVgUKH-qyJA-Ux7OMdedV8VlYj06phqBI0qZ5fWK5GBczdSVkKnzZrWT2hHhow5XW2Yg0hkZPOEQeyUgow7tper1JGaIB7cdsvtS7UYZAcWLg0YtH9NMunK64BLIIy7KntAH8i-ZtIPl2N8FpSTbtu-z3CK04AjDjG2wYadL31NgCT6DTlNr2A3U0Ld5LgjaXwv0uGwdVu1tfGfsCSH1JZLQDUhl8qjwzLRdYeDhcbxtHpgHMFhtI6vJYA0p-f2bqc1zXxzWGIqQDizlY40dlkpSUPpD1GS7y1W6U_EhMZvtGZJMFzOstmRDuyI90aU_3xNHNBqyqyoma1dZ8LsZnf5N8mE4ksKBlFUgS2o35Qqjjp932O5AymrpSUXa3aTRMYZl3_wSmum5Q5Bycjm38d-4jPzHWXyd0UOsT4HUM0RnfJl6msridu6BQmNhbk0Hx96KDH3ZmjImPx4/https://link.edgepilot.com/s/7812cb32/ZS8JRALK1061WzwD6KwzTg?u=https://linkprotect.cudasvc.com/url?a=https://marc-fer.com.br/plcokwrks&c=E,1,-sLybNQuQIP0nJD9FLRpaKo8EGk6NZD7Q7vXptCqmGv8Wmj2BcTAsUXCF7dKqtsIUBoXQ2SrkP2G2LEN16o-x4nm9yxo6LXON2zCuXcJTicCRUsTC5Y,&typo=1c#cSc#fc#3Cv#S6kvVInkCuJC2lZgBXe7reeHe/nbyx4exVlfXTBg02EA5o= ÚÙÞw9Ù®ß:ïW}ÑöýÓ·çÛSOPHTOCENCRYPTIVwbrçR¶KM¹UcT%,¡Äjj°&}çÇßdàÞÙöÑG=µeldÈ¥



- VirusTotal Analysis of URLs: 

https://www.virustotal.com/gui/url/26a68dfbfc1e1f5c6f5eba74534188024d0d85e6feaa2adc9aa8e2d4dc6e4fbe/community

https://www.virustotal.com/gui/url/bf8b2e78e7094333e704a2524ddb7c95356a5620f1e9e8f45b2e14b2a4b90ee1/community

https://www.virustotal.com/gui/url/20c5865c6d3940cbc77d8ca62b7a99d99f629038b2e5c80686a6921d6a9a7a9a/detection

https://www.virustotal.com/gui/url/d66b1d850efe5dc843f7a4cc18a952a9c574e9b824a51758a338aee42d743b36/community



- Windows Event Log Excerpts:

Information	10/17/2025 9:52:03 AM	Microsoft-Windows-Security-Auditing	4798	User Account Management	"A user's local group membership was enumerated.

Subject:
	Security ID:		SYSTEM
	Account Name:		*CENSORED*$
	Account Domain:		WORKGROUP
	Logon ID:		0x3E7

User:
	Security ID:		*CENSORED*\Administrador
	Account Name:		Administrador
	Account Domain:		*CENSORED*

Process Information:
	Process ID:		0x3ab8
	Process Name:		C:\Windows\System32\svchost.exe"
Information	10/17/2025 9:52:03 AM	Microsoft-Windows-Security-Auditing	4798	User Account Management	"A user's local group membership was enumerated.

Subject:
	Security ID:		SYSTEM
	Account Name:		*CENSORED*$
	Account Domain:		WORKGROUP
	Logon ID:		0x3E7

User:
	Security ID:		*CENSORED*\*CENSORED*
	Account Name:		*CENSORED*
	Account Domain:		*CENSORED*

Process Information:
	Process ID:		0x3ab8
	Process Name:		C:\Windows\System32\svchost.exe"
Information	10/17/2025 9:52:03 AM	Microsoft-Windows-Security-Auditing	4798	User Account Management	"A user's local group membership was enumerated.

Subject:
	Security ID:		SYSTEM
	Account Name:		*CENSORED*$
	Account Domain:		WORKGROUP
	Logon ID:		0x3E7

User:
	Security ID:		*CENSORED*\Administrador
	Account Name:		Administrador
	Account Domain:		*CENSORED*

Process Information:
	Process ID:		0x3ab8
	Process Name:		C:\Windows\System32\svchost.exe"
Information	10/17/2025 9:52:03 AM	Microsoft-Windows-Security-Auditing	4798	User Account Management	"A user's local group membership was enumerated.

Subject:
	Security ID:		SYSTEM
	Account Name:		*CENSORED*$
	Account Domain:		WORKGROUP
	Logon ID:		0x3E7

User:
	Security ID:		*CENSORED*\*CENSORED*
	Account Name:		*CENSORED*
	Account Domain:		*CENSORED*

Process Information:
	Process ID:		0x3ab8
	Process Name:		C:\Windows\System32\svchost.exe"
Information	10/17/2025 9:52:29 AM	Microsoft-Windows-Security-Auditing	4624	Logon	"An account was successfully logged on.

Subject:
	Security ID:		SYSTEM
	Account Name:		*CENSORED*$
	Account Domain:		WORKGROUP
	Logon ID:		0x3E7

Logon Information:
	Logon Type:		5
	Restricted Admin Mode:	-
	Remote Credential Guard:	-
	Virtual Account:		No
	Elevated Token:		Yes

Impersonation Level:		Impersonation

New Logon:
	Security ID:		SYSTEM
	Account Name:		SYSTEM
	Account Domain:		NT AUTHORITY
	Logon ID:		0x3E7
	Linked Logon ID:		0x0
	Network Account Name:	-
	Network Account Domain:	-
	Logon GUID:		{00000000-0000-0000-0000-000000000000}

Process Information:
	Process ID:		0x46c
	Process Name:		C:\Windows\System32\services.exe

Network Information:
	Workstation Name:	-
	Source Network Address:	-
	Source Port:		-

Detailed Authentication Information:
	Logon Process:		Advapi  
	Authentication Package:	Negotiate
	Transited Services:	-
	Package Name (NTLM only):	-
	Key Length:		0

This event is generated when a logon session is created. It is generated on the computer that was accessed.

The subject fields indicate the account on the local system which requested the logon. This is most commonly a service such as the Server service, or a local process such as Winlogon.exe or Services.exe.

The logon type field indicates the kind of logon that occurred. The most common types are 2 (interactive) and 3 (network).

The New Logon fields indicate the account for whom the new logon was created, i.e. the account that was logged on.

The network fields indicate where a remote logon request originated. Workstation name is not always available and may be left blank in some cases.

The impersonation level field indicates the extent to which a process in the logon session can impersonate.

The authentication information fields provide detailed information about this specific logon request.
	- Logon GUID is a unique identifier that can be used to correlate this event with a KDC event.
	- Transited services indicate which intermediate services have participated in this logon request.
	- Package name indicates which sub-protocol was used among the NTLM protocols.
	- Key length indicates the length of the generated session key. This will be 0 if no session key was requested."
Information	10/17/2025 9:52:29 AM	Microsoft-Windows-Security-Auditing	4672	Special Logon	"Special privileges assigned to new logon.

Subject:
	Security ID:		SYSTEM
	Account Name:		SYSTEM
	Account Domain:		NT AUTHORITY
	Logon ID:		0x3E7

Privileges:		SeAssignPrimaryTokenPrivilege
			SeTcbPrivilege
			SeSecurityPrivilege
			SeTakeOwnershipPrivilege
			SeLoadDriverPrivilege
			SeBackupPrivilege
			SeRestorePrivilege
			SeDebugPrivilege
			SeAuditPrivilege
			SeSystemEnvironmentPrivilege
			SeImpersonatePrivilege
			SeDelegateSessionUserImpersonatePrivilege"
Information	10/17/2025 9:52:29 AM	Microsoft-Windows-Security-Auditing	4798	User Account Management	"A user's local group membership was enumerated.

Subject:
	Security ID:		SYSTEM
	Account Name:		*CENSORED*$
	Account Domain:		WORKGROUP
	Logon ID:		0x3E7

User:
	Security ID:		*CENSORED*\Administrador
	Account Name:		Administrador
	Account Domain:		*CENSORED*

Process Information:
	Process ID:		0x1430
	Process Name:		C:\Program Files\Malwarebytes\Anti-Malware\MBAMService.exe"
Information	10/17/2025 9:52:29 AM	Microsoft-Windows-Security-Auditing	4798	User Account Management	"A user's local group membership was enumerated.

Subject:
	Security ID:		SYSTEM
	Account Name:		*CENSORED*$
	Account Domain:		WORKGROUP
	Logon ID:		0x3E7

User:
	Security ID:		*CENSORED*\*CENSORED*
	Account Name:		*CENSORED*
	Account Domain:		*CENSORED*

Process Information:
	Process ID:		0x1430
	Process Name:		C:\Program Files\Malwarebytes\Anti-Malware\MBAMService.exe"
Information	10/17/2025 9:52:29 AM	Microsoft-Windows-Security-Auditing	4798	User Account Management	"A user's local group membership was enumerated.

Subject:
	Security ID:		SYSTEM
	Account Name:		*CENSORED*$
	Account Domain:		WORKGROUP
	Logon ID:		0x3E7

User:
	Security ID:		*CENSORED*\DefaultAccount
	Account Name:		DefaultAccount
	Account Domain:		*CENSORED*

Process Information:
	Process ID:		0x1430
	Process Name:		C:\Program Files\Malwarebytes\Anti-Malware\MBAMService.exe"
Information	10/17/2025 9:52:29 AM	Microsoft-Windows-Security-Auditing	4798	User Account Management	"A user's local group membership was enumerated.

Subject:
	Security ID:		SYSTEM
	Account Name:		*CENSORED*$
	Account Domain:		WORKGROUP
	Logon ID:		0x3E7

User:
	Security ID:		*CENSORED*\Invitado
	Account Name:		Invitado
	Account Domain:		*CENSORED*

Process Information:
	Process ID:		0x1430
	Process Name:		C:\Program Files\Malwarebytes\Anti-Malware\MBAMService.exe"
Information	10/17/2025 9:52:29 AM	Microsoft-Windows-Security-Auditing	4798	User Account Management	"A user's local group membership was enumerated.

Subject:
	Security ID:		SYSTEM
	Account Name:		*CENSORED*$
	Account Domain:		WORKGROUP
	Logon ID:		0x3E7

User:
	Security ID:		*CENSORED*\WDAGUtilityAccount
	Account Name:		WDAGUtilityAccount
	Account Domain:		*CENSORED*

Process Information:
	Process ID:		0x1430
	Process Name:		C:\Program Files\Malwarebytes\Anti-Malware\MBAMService.exe"
Information	10/17/2025 9:52:29 AM	Microsoft-Windows-Security-Auditing	4798	User Account Management	"A user's local group membership was enumerated.

Subject:
	Security ID:		SYSTEM
	Account Name:		*CENSORED*$
	Account Domain:		WORKGROUP
	Logon ID:		0x3E7

User:
	Security ID:		*CENSORED*\*CENSORED*
	Account Name:		*CENSORED*
	Account Domain:		*CENSORED*

Process Information:
	Process ID:		0x1430
	Process Name:		C:\Program Files\Malwarebytes\Anti-Malware\MBAMService.exe"
Information	10/17/2025 9:52:29 AM	Microsoft-Windows-Security-Auditing	4798	User Account Management	"A user's local group membership was enumerated.

Subject:
	Security ID:		SYSTEM
	Account Name:		*CENSORED*$
	Account Domain:		WORKGROUP
	Logon ID:		0x3E7

User:
	Security ID:		*CENSORED*\DefaultAccount
	Account Name:		DefaultAccount
	Account Domain:		*CENSORED*

Process Information:
	Process ID:		0x1430
	Process Name:		C:\Program Files\Malwarebytes\Anti-Malware\MBAMService.exe"
Information	10/17/2025 9:52:29 AM	Microsoft-Windows-Security-Auditing	4798	User Account Management	"A user's local group membership was enumerated.

Subject:
	Security ID:		SYSTEM
	Account Name:		*CENSORED*$
	Account Domain:		WORKGROUP
	Logon ID:		0x3E7

User:
	Security ID:		*CENSORED*\WDAGUtilityAccount
	Account Name:		WDAGUtilityAccount
	Account Domain:		*CENSORED*

Process Information:
	Process ID:		0x1430
	Process Name:		C:\Program Files\Malwarebytes\Anti-Malware\MBAMService.exe"
Information	10/17/2025 9:53:25 AM	Microsoft-Windows-Security-Auditing	4799	Security Group Management	"A security-enabled local group membership was enumerated.

Subject:
	Security ID:		*CENSORED*\*CENSORED*
	Account Name:		*CENSORED*
	Account Domain:		*CENSORED*
	Logon ID:		0x2A144

Group:
	Security ID:		BUILTIN\Administradores
	Group Name:		Administradores
	Group Domain:		Builtin

Process Information:
	Process ID:		0x7ce8
	Process Name:		C:\Windows\System32\taskhostw.exe"
Information	10/17/2025 9:53:45 AM	Microsoft-Windows-Security-Auditing	4624	Logon	"An account was successfully logged on.

Subject:
	Security ID:		SYSTEM
	Account Name:		*CENSORED*$
	Account Domain:		WORKGROUP
	Logon ID:		0x3E7

Logon Information:
	Logon Type:		5
	Restricted Admin Mode:	-
	Remote Credential Guard:	-
	Virtual Account:		No
	Elevated Token:		Yes

Impersonation Level:		Impersonation

New Logon:
	Security ID:		SYSTEM
	Account Name:		SYSTEM
	Account Domain:		NT AUTHORITY
	Logon ID:		0x3E7
	Linked Logon ID:		0x0
	Network Account Name:	-
	Network Account Domain:	-
	Logon GUID:		{00000000-0000-0000-0000-000000000000}

Process Information:
	Process ID:		0x46c
	Process Name:		C:\Windows\System32\services.exe

Network Information:
	Workstation Name:	-
	Source Network Address:	-
	Source Port:		-

Detailed Authentication Information:
	Logon Process:		Advapi  
	Authentication Package:	Negotiate
	Transited Services:	-
	Package Name (NTLM only):	-
	Key Length:		0

This event is generated when a logon session is created. It is generated on the computer that was accessed.

The subject fields indicate the account on the local system which requested the logon. This is most commonly a service such as the Server service, or a local process such as Winlogon.exe or Services.exe.

The logon type field indicates the kind of logon that occurred. The most common types are 2 (interactive) and 3 (network).

The New Logon fields indicate the account for whom the new logon was created, i.e. the account that was logged on.

The network fields indicate where a remote logon request originated. Workstation name is not always available and may be left blank in some cases.

The impersonation level field indicates the extent to which a process in the logon session can impersonate.

The authentication information fields provide detailed information about this specific logon request.
	- Logon GUID is a unique identifier that can be used to correlate this event with a KDC event.
	- Transited services indicate which intermediate services have participated in this logon request.
	- Package name indicates which sub-protocol was used among the NTLM protocols.
	- Key length indicates the length of the generated session key. This will be 0 if no session key was requested."
Information	10/17/2025 9:53:45 AM	Microsoft-Windows-Security-Auditing	4672	Special Logon	"Special privileges assigned to new logon.

Subject:
	Security ID:		SYSTEM
	Account Name:		SYSTEM
	Account Domain:		NT AUTHORITY
	Logon ID:		0x3E7

Privileges:		SeAssignPrimaryTokenPrivilege
			SeTcbPrivilege
			SeSecurityPrivilege
			SeTakeOwnershipPrivilege
			SeLoadDriverPrivilege
			SeBackupPrivilege
			SeRestorePrivilege
			SeDebugPrivilege
			SeAuditPrivilege
			SeSystemEnvironmentPrivilege
			SeImpersonatePrivilege
			SeDelegateSessionUserImpersonatePrivilege"
Information	10/17/2025 9:53:45 AM	Microsoft-Windows-IsolatedUserMode	5	None	Secure Trustlet NULL Id 0 and Pid 0 started with status STATUS_SUCCESS.
Information	10/17/2025 9:53:45 AM	Microsoft-Windows-IsolatedUserMode	1	None	Secure Trustlet \??\C:\WINDOWS\System32\NgcIso.exe Id 6 and Pid 20136 started with status STATUS_SUCCESS.
Information	10/17/2025 9:53:53 AM	Microsoft-Windows-Security-Auditing	5380	User Account Management	"Vault Find Credential.

Subject:
	Security ID:		*CENSORED*\*CENSORED*
	Account Name:		*CENSORED*
	Account Domain:		*CENSORED*
	Logon ID:		0x2A215

This event occurs when a user finds stored vault credentials."
Information	10/17/2025 9:53:53 AM	Microsoft-Windows-Security-Auditing	5382	User Account Management	"Vault credentials were read.

Subject:
	Security ID:		*CENSORED*\*CENSORED*
	Account Name:		*CENSORED*
	Account Domain:		*CENSORED*
	Logon ID:		0x2A215

This event occurs when a user reads a stored vault credential."
Information	10/17/2025 9:54:09 AM	Microsoft-Windows-Security-Auditing	4798	User Account Management	"A user's local group membership was enumerated.

Subject:
	Security ID:		SYSTEM
	Account Name:		*CENSORED*$
	Account Domain:		WORKGROUP
	Logon ID:		0x3E7

User:
	Security ID:		*CENSORED*\Administrador
	Account Name:		Administrador
	Account Domain:		*CENSORED*

Process Information:
	Process ID:		0x3ab8
	Process Name:		C:\Windows\System32\svchost.exe"
Information	10/17/2025 9:54:09 AM	Microsoft-Windows-Security-Auditing	4798	User Account Management	"A user's local group membership was enumerated.

Subject:
	Security ID:		SYSTEM
	Account Name:		*CENSORED*$
	Account Domain:		WORKGROUP
	Logon ID:		0x3E7

User:
	Security ID:		*CENSORED*\*CENSORED*
	Account Name:		*CENSORED*
	Account Domain:		*CENSORED*

Process Information:
	Process ID:		0x3ab8
	Process Name:		C:\Windows\System32\svchost.exe"
Information	10/17/2025 9:54:09 AM	Microsoft-Windows-Security-Auditing	4798	User Account Management	"A user's local group membership was enumerated.

Subject:
	Security ID:		SYSTEM
	Account Name:		*CENSORED*$
	Account Domain:		WORKGROUP
	Logon ID:		0x3E7

User:
	Security ID:		*CENSORED*\Administrador
	Account Name:		Administrador
	Account Domain:		*CENSORED*

Process Information:
	Process ID:		0x3ab8
	Process Name:		C:\Windows\System32\svchost.exe"
Information	10/17/2025 9:54:09 AM	Microsoft-Windows-Security-Auditing	4798	User Account Management	"A user's local group membership was enumerated.

Subject:
	Security ID:		SYSTEM
	Account Name:		*CENSORED*$
	Account Domain:		WORKGROUP
	Logon ID:		0x3E7

User:
	Security ID:		*CENSORED*\*CENSORED*
	Account Name:		*CENSORED*
	Account Domain:		*CENSORED*

Process Information:
	Process ID:		0x3ab8
	Process Name:		C:\Windows\System32\svchost.exe"
Information	10/17/2025 9:55:27 AM	Microsoft-Windows-Security-Auditing	4798	User Account Management	"A user's local group membership was enumerated.

Subject:
	Security ID:		SYSTEM
	Account Name:		*CENSORED*$
	Account Domain:		WORKGROUP
	Logon ID:		0x3E7

User:
	Security ID:		*CENSORED*\Administrador
	Account Name:		Administrador
	Account Domain:		*CENSORED*

Process Information:
	Process ID:		0x3ab8
	Process Name:		C:\Windows\System32\svchost.exe"
Information	10/17/2025 9:55:27 AM	Microsoft-Windows-Security-Auditing	4798	User Account Management	"A user's local group membership was enumerated.

Subject:
	Security ID:		SYSTEM
	Account Name:		*CENSORED*$
	Account Domain:		WORKGROUP
	Logon ID:		0x3E7

User:
	Security ID:		*CENSORED*\*CENSORED*
	Account Name:		*CENSORED*
	Account Domain:		*CENSORED*

Process Information:
	Process ID:		0x3ab8
	Process Name:		C:\Windows\System32\svchost.exe"
Information	10/17/2025 9:55:27 AM	Microsoft-Windows-Security-Auditing	4798	User Account Management	"A user's local group membership was enumerated.

Subject:
	Security ID:		SYSTEM
	Account Name:		*CENSORED*$
	Account Domain:		WORKGROUP
	Logon ID:		0x3E7

User:
	Security ID:		*CENSORED*\Administrador
	Account Name:		Administrador
	Account Domain:		*CENSORED*

Process Information:
	Process ID:		0x3ab8
	Process Name:		C:\Windows\System32\svchost.exe"
Information	10/17/2025 9:55:27 AM	Microsoft-Windows-Security-Auditing	4798	User Account Management	"A user's local group membership was enumerated.

Subject:
	Security ID:		SYSTEM
	Account Name:		*CENSORED*$
	Account Domain:		WORKGROUP
	Logon ID:		0x3E7

User:
	Security ID:		*CENSORED*\*CENSORED*
	Account Name:		*CENSORED*
	Account Domain:		*CENSORED*

Process Information:
	Process ID:		0x3ab8
	Process Name:		C:\Windows\System32\svchost.exe"

