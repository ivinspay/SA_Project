## Code Review Strategy  
For our code review strategy, we decided to do __scenario-based__ for our manual code review and ___ for our automated code review.  

### What challenges did we expect before starting the code review?  
* In terms of starting this part, it was essential for our team to pick the right code review strategy to set ourselves up for success. As we were considering check-list as an alternative, scenario based helped bring in all other aspects from previous sections as those were; assurance cases, mis-use cases, and threat modeling. This strategy is only effective as it defines the criteria for what its representing. Each member was tasked with looking at past scenarios from one of the three previous sections. This gives different perspective and reviewers, to look at the code and what hows its designed and what security flaws are brought to light. This is effective and shows that even in a system when 'no results are found' does not mean there are no flaws. So, by applying this knowledge to our project there will always be some type of improvement needed to be made.
* The challenges technically were going to be making sense of using tools and what the scan was trying to say. This was also helpful to have multiple people tackle this segment to know results are consistent and both can brainstorm how to start this project off most thoroughly. But, as most things some issues will arise the more things are worked on. 
### How did our code review strategy attempt to address the anticipated challenge?  
* The code review provided a structural way of each person looking at past sections and what was deemed to be a weakness in current systems code. This then takes a deeper dive to then understand what the source code is saying, while also using scanning tools to give other information. Security itself is following guidelines and interpreting data differently based on what team is looking for or trying to convey. The approach of how every person did on displaying each CWE gives such great insight that really enhanced Zulips current layout. 
* The tools on other hand, conducted a more thorough code review not just simply scanning code. Zulips codebase had over 9,000 files and 500,000 lines of code...which is ALOT. The automated scanning tools, were able to scan 6,000 files. This narrowed down which parts of the codebase required/needed further manual investigation and then identifying where security controls were implemented. The tools also made it much easier to map and identify threats to their corresponding CWEs and then that conducted more targeted code process elimination. At that point, everyone manages to determining whether the existing security controls were sufficent enoough to mitigate threats we specifically recongnized. The amount of tinme saved reduced the amount of code needed for a mmore manual code review approach.
  
## Findings from our Manual Code Review  

Assurance Case: Account Issues 
* 1) CWE-862: Missing Authorization --> Claims: 1, 2, 3
C1/SR21: Verify user authorization for profile changes.
C2/SR22: Prevent unauthorized profile changes.
C3/SR23: Admins can restrict profile changes (policy/config).
  
File referenced: zerver/views/users.py

* The evidence pertaining to these three claims, are based on if another user can modify and make any sort of modifications without proper authorization to do so. The strongest evidence that shows permissions of who is making the request at that, is the defined new_email code. Say that user does not have permission, the code will show an authorization error instead of executing to what was trying to be changed by unauthorized user.
  
<img width="600" height="86" alt="Screenshot 2026-12-05 at 6 58 34 PM" src="https://github.com/user-attachments/assets/e5a7d06f-a7c0-44f7-8a4d-27e31e313d39" />

* The second evidence gathered from file is a simple yet needed guard rail. This line of code shows that the user who is suppose to be admin(realm), if another user then tries to changes that users role will be rejected by Zulip's request to flag that unauthorized use. Before this snippet of code, in the code it was designed to require that current user has permissions, which is a good sign that provides this section to grant or remove that role if its question by system. 
  
<img width="391" height="50" alt="Screenshot 2026-12-05 at 7 07 03 PM" src="https://github.com/user-attachments/assets/64d5dc16-f8a5-41da-b2b4-b37566beaf0e" />

Weaknesses:
* From looking at this specific files source code, there was a few weaknesses that stood out in terms of claims 1-3 that were trying to answer. First there was a function called to check if anyone changes a user full name and the code does not show if there are any controls in place to check. This can be an issue if an unauthprized user can chnage someones name then through that user they can get access into systems information.
  
<img width="639" height="89" alt="Screenshot 2026-12-05 at 7 15 21 PM" src="https://github.com/user-attachments/assets/305fd947-dbf1-4e89-af0b-7410257c5e94" />

* Another weakness within Zulip source code, is that it does check that user is admin before allowing that user to make role changes in system. This is good in terms of security, but if they are trying to prevent unauthorized admins to modify outside roles then there need to be checks constantly to catch anyone user at any time. 

<img width="635" height="481" alt="Screenshot 2026-12-05 at 7 18 24 PM" src="https://github.com/user-attachments/assets/d6ed12b9-73c1-4c9b-be55-071adfd00ad3" />

**AI Notes**: Asked chat based on Assurance Case that if it can narrow down exact files to look specific CWE and thats how each gathered data accordingly and efficiently. Focused on Claims 1-3 instead of 4 and 5 for that case, while it shows more of systems weakness at a authorization level. 

* 2) CWE-532: Insertion of Sensitive Information into Log Files
  
CodeQL found 24 instances of Clear-text logging of sensitive information. Diving into a few of these, I found that in instance #41 there is a management command that would print the login info such as a user’s email, password, and API key to the admin terminal. The 
admin would have to use manage.py print_initial_password. This is a legitimate pattern but should be marked as accepted risk because in zerver/lib/initial_password.py, initial_password only generates a password when INITIAL_PASSWORD_SALT is set, which Zulip only does 
in development. In production servers, it returns None. However, the API key will still be printed in a production server. This is a low risk because running the command requires shell access to the server. I also checked other findings and found that they print logged 
file paths and IDs which are not sensitive, so I classified them as false positives.  
  
**AI note**: I figured out how to run CodeQL on the code repository but when checking the results, it didn’t really make a whole lot of sense to me. When doing research on how past teams tackled this portion of the project, I noticed a handful of people mentioned their 
use of AI to help tackle the code review. I asked Claude for some recommendations on things to look for in the results of the CodeQL response, and had it group the findings by CWE. I also asked how to determine if the risk should be classified as accepted, a false 
positive, or something to investigate remediation.  

* 3) Missing Operator Identity in Audit Log

- Location: zerver/actions/users.py
-	Related Misuse Case: Hide unauthorized admin
-	Threat report: Finding #25 Insufficient Auditing
- Related CWE-778: Insufficient Logging, CWE-223: Omission of Security-relevant Information


```
def do_change_can_create_users(user_profile: UserProfile, value: bool) -> None:
    event_time = timezone_now()
    old_value = user_profile.can_create_users

    user_profile.can_create_users = value
    user_profile.save(update_fields=["can_create_users"])

    RealmAuditLog.objects.create(
        realm=user_profile.realm,
        event_type=AuditLogEventType.USER_SPECIAL_PERMISSION_CHANGED,
        event_time=event_time,
        acting_user=None,
        modified_user=user_profile,
        extra_data={
            RealmAuditLog.OLD_VALUE: old_value,
            RealmAuditLog.NEW_VALUE: value,
            "property": "can_create_users",
        },
    )

```
Description and Risk
- Zulip logs when a server operator grants or revokes permissions to create users. The audit log identifies the account affected, time of change, and what was changed. However, it leaves out who made the change. This creates a problem when an unauthorize change is made and the team unable to figure who made the change. 

Suggestion and Mitigation: 
-	Include the identity of the Sever operator who made the change. 
-	If this change is automated through a script, record the service account that made the change as the acting user so that the action can be traced back to a source. 
- Required that the operator be identified before making a change.

Assurance Case: Notifications

CWE-327: Use of a Broken or Risky Cryptographic Algorithm (and CWE-328: Use of Weak Hash) --> Claims: C1, C2
C1: Push notifications reach only the intended recipient.
C2: Notification content is unreadable in transit.

Evidence E1: End-to-end encryption (specifically Zulip's push notification payload encryption using PUSH_NOTIFICATION_ENCRYPTION_ONLINE / zlib + Fernet/AES symmetric encryption between the Zulip server, mobile push notification bouncer, and mobile client).
Rebuttal R1 / R3: A malicious actor intercepts a message in transit, or weak/outdated cryptographic primitives expose notification payloads while routed through external push gateways (APNs/FCM/bouncer).

File referenced: zerver/lib/push_notifications.py (and zilencer/views.py for bouncer relay handling)

Description and Risk: Zulip encrypts mobile push notification payloads before forwarding them through the Zulip Mobile Push Notification Service (bouncer) to Apple (APNs) and Google (FCM) so that third-party push relays cannot read message content in transit (supporting C2 and E1). However, if any fallback path, legacy mobile client compatibility mode, or auxiliary token/digest calculation relies on weak cryptographic algorithms or hashing (CWE-327 / CWE-328), an attacker intercepting traffic (R1) or compromising a relay could weaken confidentiality guarantees.

Weaknesses / Code Check Areas: Verify that push payload encryption strictly enforces modern authenticated encryption (such as AES-GCM or Fernet with SHA-256 HMAC) and rejects unencrypted or legacy weak-cipher fallbacks for registered push devices.

CWE-338: Use of Cryptographically Weak PRNG (and CWE-330: Use of Insufficiently Random Values) --> Claims: C1, C3, C4
C1: Push notifications reach only the intended recipient.
C3: Only authenticated servers and devices can send/receive notifications.
C4: Compromised accounts can be cut off.

Evidence E2 / E3: Authenticated device/push registration (PushDeviceToken registration and per-device encryption keys) and API key/session/device token revocation upon account deactivation.

File referenced: zerver/views/push_notifications.py and zerver/lib/push_notifications.py

Description and Risk: When a mobile device registers to receive push notifications, Zulip associates a device token (apns_device_token / gcm_registration_id) and symmetric encryption key with the authenticated user session (C3 / E3), and revokes/unregisters those device tokens when a user logs out or deactivates their account (C4 / E2). If per-device encryption keys, challenge nonces, or push registration identifiers were generated using a non-cryptographic PRNG (like Python's standard random module instead of secrets or os.urandom), an attacker could predict device registration secrets or hijack push notification delivery intended for another recipient (C1).

Suggestion and Mitigation: Ensure all push device encryption keys and registration secrets are generated exclusively via secrets.token_bytes() / os.urandom(), and confirm PushDeviceToken records are immediately invalidated during user deactivation or session revocation.

**AI Note:** I initially used Gemini to map specific CWEs to the CodeQL results, then looking at the assurance cases, used Gemini to map the assurance cases and specific CWEs.

## Findings from our Automated Code Scanning  
For one of our automated code scanning tools, we decided to use CodeQL built into GitHub. After forking Zulip into a test repository and running a CodeQL scan, it came back with 70 findings. 64 highs, 6 mediums, and 5 were marked with “Test”.  
![codeql_results](images/codeql_results.png)  

Semgrep 

We ran Semgrep Community Edition 1.188.0 against the latest commit from Zulip's main branch. Semgrep scanned the Git-tracked files using its default community ruleset (--config p/default). It ran 605 rules across 6,216 files and reported 302 findings. Of the 302 findings, 73 were rated high, 225 medium, and 4 low. None were rated critical. The table below lists all 73 high-severity alerts and the mapped CWEs.


| CWE | Finding | Vulnerability description from Semgrep  | Severity | Alerts |
|---|---|---|---|---:|
| CWE-89 | SQL injection | Avoiding SQL string concatenation: untrusted input concatenated with raw SQL query can result in SQL Injection. In order to execute raw query safely, prepared statement should be used. SQLAlchemy provides TextualSQL to easily used prepared statement with named parameters. For complex SQL composition, use SQL Expression Language or Schema Definition Language. In most cases, SQLAlchemy ORM will be a better option. | High | 49 |
| CWE-798 | Generic API key | Generic API Key detected | High | 8 |
| CWE-798 | AWS access key ID | AWS Access Key ID Value detected. This is a sensitive credential and should not be hardcoded here. Instead, read this value from an environment variable or keep it in a separate, private file. | High | 7 |
| CWE-798 | Heroku API key | Heroku API Key detected | High | 6 |
| CWE-113 | HTTP header injection | The $s3_hostname path parameter is added as a header in the response. This could allow an attacker to inject a newline and add a new header into the response. This is called HTTP response splitting. To fix, do not allow whitespace in the path parameter: '[^\s]+'. | High | 1 |
| CWE-250 | Unnecessary container privileges | By not specifying a USER, a program in the container may run as 'root'. This is a security hazard. If an attacker can control a process running as root, they may have control over the container. Ensure that the last USER in a Dockerfile is a USER other than 'root'. | High | 1 |
| CWE-776 | XML entity expansion | Detected use of xmlrpc. xmlrpc is not inherently safe from vulnerabilities. Use defusedxml.xmlrpc instead. | High | 1 |
| | **Total high-severity alerts** | | | **73** |

Bandit 

Bandit reported 1,275 alerts on the Zulip commit with 14 high, 39 medium, and 1,222 low. The table below lists all 14 high-severity alerts and the mapped CWEs.

| CWE | Finding | Vulnerability description from Bandit  | Severity | Alerts |
|---|---|---|---|---:|
| CWE-327 | Weak SHA-1 hashing (B324) | Use of weak SHA1 hash for security. Consider usedforsecurity=False | High | 12 |
| CWE-327 | Weak MD5 hashing (B324) | Use of weak MD5 hash for security. Consider usedforsecurity=False | High | 1 |
| CWE-94 | Jinja2 template autoescaping (B701) | Using jinja2 templates with autoescape=False is dangerous and can lead to XSS. Ensure autoescape=True or use the select_autoescape function to mitigate XSS vulnerabilities. | High | 1 |
| | **Total high-severity alerts** | | | **14** |

Full Reports 
- [CodeQL](reports/Semgrep.md)
- [Semgrep](reports/CodeQL.md)
- [Bandit](reports/Bandit.md)
  
AI Usage: Asked ChatGPT To create seperate markdown reports for each scan

### Summary of Key Findings (CWE Mappings, Risk Levels, etc.)  
everyone add a section based on there part

* CWE Mapping: CWE-862: Missing Authorization
* Risk level: Low, based on review of source code this component checks more permissions before allowing role changes. That is only negative if the name of user is changed to allow access so since the 'full name' function passes through more checks seems to be a positive outcome. 
* Key findings: The impact of authorization checks are huge and if one is missing, could modify another user's account privileges to need to access any information needed. To note, this could be a bigger issue if no additional testing is done to analyze permissions checks more regularly through all aspects when looking at authorization. 

### OSS Project Pull Requests, Issues, Discussions  
?
## Collaboration  
Payten - I started out the project by emphasizing picking the correct review strategy for our specific project architecture. This then led the team to looking at past mis-use, assurance, and threat modeling from there sections. Next, each looked at what weakness each claim or case brought and analyzed how the code played a huge part in terms of design of overall security mechanisms. I also then explained how the code review helped anticipated challenge of code review. Most times challenges arise or ones you did not knew existed until experimenting with factors and looking at what is given in terms of source code. Since the use of scanning tool saved overall time that helped get to needed files faster to then explore those instead of going through thousands of resources to finally answer question at hand. Lastly, I added a CWE-862 about missing authorization that connected to my assurance case of authorization issues. The overall source code looked strong, but the lack of constant permissions checks will be a negative impact for Zulip if not implemented sooner than later. 
