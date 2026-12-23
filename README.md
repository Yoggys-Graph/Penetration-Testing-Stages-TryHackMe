# Penetration Testing Stages

**Type:** TryHackMe lab, simulated penetration test engagement

**Skills:** Scoping, OSINT, vulnerability scanning, Metasploit, privilege escalation concepts, reporting, attacker methodology

## Scenario

ACME gave permission to perform a penetration test engagement. A statement of work and scoping document were provided by email to define authorized targets and begin the engagement.

This lab walked through the stages of a penetration test against a simulated ACME system.

## Stages Completed

### 1. Engagement and Scoping
Reviewed the pentest engagement email from Fred Bloggs and the attached statement of work and scoping document. Testing only proceeds within authorized scope.

### 2. Information Gathering and OSINT
Used open-source information to identify people and systems linked to the organization, including an HR administrator profile, to find an IP address linked to a system the organization might be running.

### 3. Vulnerability Scanning
Scanned the target IP address for vulnerabilities. The scan reported the service was vulnerable, including web and login exposure.

### 4. Exploitation
Used Metasploit against the vulnerable target:

```text
msf exploit(handler) > exploit -k -z
[*] Exploit running as background job
[*] Started reverse TCP handler
[*] Sending stage to target
[*] Meterpreter session 1 opened
meterpreter >
```

### 5. Privilege Escalation
After gaining access as a lower-privileged user, the next stage was escalating to administrator level to access more valuable information.

### 6. Reporting
Submitted a pentest report to ACME. Feedback confirmed several critical vulnerabilities were found in the application and high-privileged user accounts created during testing were removed.

## Evidence

![Pentest engagement email and scoping document from Fred Blogs](screenshots/01-pentest-engagement-scope.png)

![Vulnerability scan of target IP address](screenshots/02-vulnerability-scan.png)

![Metasploit exploitation opening a Meterpreter session](screenshots/03-metasploit-exploitation.png)

![Pentest engagement email and report feedback from ACME](screenshots/04-pentest-report-feedback.png)

## Blue-Team Takeaways

Understanding attacker stages improves SOC detection:

| Attacker Stage | SOC Detection Opportunity |
| --- | --- |
| OSINT | Monitor exposed employee and system information |
| Scanning | Alert on repeated port and vulnerability scans |
| Exploitation | Alert on reverse connections and unusual processes |
| Privilege Escalation | Alert on new admin accounts and privilege changes |
| Post-exploitation | Monitor data access by newly privileged accounts |

Relevant MITRE ATT&CK techniques: T1595 Active Scanning, T1190 Exploit Public-Facing Application, T1078 Valid Accounts, T1068 Exploitation for Privilege Escalation.

## Lessons Learned

- Authorization and scope come before any technical testing.
- Public information about staff and systems helps attackers choose targets.
- A single vulnerable exposed service can lead to full system access.
- Reporting and cleanup, removing test admin accounts, are part of the engagement.

## Limitations

Guided TryHackMe simulation against a fictional ACME environment. No real organization was tested.
