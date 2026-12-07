## Code Review Strategy  
For our code review strategy, we decided to do __scenario-based__ for our manual code review and __CodeQL, Semgrep, and Bandit__ for our automated code review.  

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

AI Usage: 
- I asked ChatGPT to examine the audit logging code for CWE-778 (Insufficient Logging) and focus on actions performed by admins. Check whether the logging code identifies key details such as what actions were performed, what accounts where affected, and who made the changes. I also asked it to point out code that performs actions that are hard to trace. I then asked if there any other CWEs this finding could apply to and it mapped CWE-223 (Omission of Security Relevant Information) as well. AI was also used to help with the mapping of CWE’s to the findings of the automated scans as well. This made the analyses easier because it gave us examples of what to look for in the code during the manual reviews. I also ask for help with styling and formatting of charts for a clearing presentation of automated findings.




* 4) CWE-924: Improper Enforcement of Message Integrity During Transmission in a Communication Channel

* Related STRIDE Threat: Tampering

* Safety Mechanism: Zulip uses organization credentials and TLS certificate verification when communicating with its push notification bouncer.

* Observation:
The send_to_push_bouncer() function in zerver/lib/remote_server.py sends requests using PushBouncerSession, with verify=True to enable TLS certificate verification. It also uses the organization's ID and key through HTTP Basic Authentication to authenticate requests to the bouncer. These measures help protect transmitted data against interception and unauthorized modification.

<img width="707" height="761" alt="Screenshot 2026-12-06 at 9 51 01 PM" src="https://github.com/user-attachments/assets/64009d0b-5794-46b4-b55a-0afe52163a23" />

* Potential Weaknesses:
Although the reviewed implementation uses organization credentials and TLS certificate verification, further investigation would be needed to establish whether all notification communication paths consistently enforce equivalent authentication and message-integrity protections. The review did not establish whether all notification payloads receive additional validation before processing.

* Risk and Security Impact:
If another notification communication path lacks adequate authentication or integrity protections, an attacker could potentially manipulate notification-related information or impersonate a trusted communication source. This could result in unauthorized notifications or altered notification information.

* Finding:
No direct CWE-924 vulnerability was confirmed in the reviewed code. The implementation demonstrates existing transport-security measures that help protect the integrity and authenticity of server-to-bouncer communication.

* Files Referenced:
-zerver/lib/remote_server.py
-zerver/lib/push_notifications.py
  
* Suggestion and Mitigation:
- Enforce HTTPS/TLS with certificate verification for all notification-related communication paths.
- Maintain secure authentication between the Zulip server and push notification bouncer.
- Validate notification requests and payloads before processing them.
- Regularly review communication paths to ensure message integrity and authenticity protections are consistently applied.

* 5) CWE-770: Allocation of Resources Without Limits or Throttling

* Related STRIDE Threat: Denial of Service

* Safety Mechanism: Zulip implements rate limiting using the Generic Cell Rate Algorithm (GCRA), a leaky-bucket variant, with Redis tracking request timing and limits.

* Observation:
Requests exceeding configured limits are rejected through RateLimitedError. The implementation also provides methods for manually blocking and unblocking entities and checking remaining API calls.

<img width="708" height="740" alt="Screenshot 2026-12-06 at 10 08 15 PM" src="https://github.com/user-attachments/assets/eba33c52-baad-4d1f-9764-612b32456130" />

* Potential Limitation:
An attacker using a compromised account could potentially exhaust that account's request allowance, temporarily preventing the legitimate user from making requests. This could interfere with normal communication.

* Finding:
No direct CWE-770 vulnerability was confirmed in the reviewed code. The rate-limiting implementation demonstrates an existing protective mechanism, although the effects of compromised-account abuse warrant consideration.

* Files Referenced:
zerver/lib/rate_limiter.py

* Suggestion and Mitigation:
- Implement appropriate rate limiting to prevent excessive notification requests.
- Establish resource limits for notification processing.
- Monitor unusual notification request activity.
- Ensure that excessive requests cannot prevent legitimate notifications from being processed and delivered.

**AI Note:** I initially used Gemini to map specific CWEs to the CodeQL results. Then, by looking at the assurance cases and threat models, I used Gemini to map the threat models and assurance case (Notifications) to specific CWEs. Later, I used ChatGPT to clarify and make the connections clearer.

**6) CWE-863: Incorrect Authorization**
 
* **Related Threat Model:** Zulip Sign-in, Messaging and Attachments
* **Code Location:** zerver/lib/upload.py (validate_attachment_request()) and zerver/views/upload.py (serve_file())
* **Evidence:**
We examined how Zulip handles authorization when users attempt to access uploaded attachments, during our manual code review. The validate_attachment_request() function checks for several conditions, including file ownership, channel membership, direct message recipients, and user permissions. If a user does not meet the authorization requirements, access is denied. The serve_file() function will then return a 403 Forbidden message or redirect an anonymous user to the login page.
![Validate Attachment Request](images/CWE863part2.png)

![Serve File](images/CWE863.png)


* **Potential Weakness:**
Although Zulip has several authorization checks, the complexity of these checks could make it difficult to make sure that permissions are being enforced. For example, attachment access depends on several conditions including the channels a user is subscribed to, message history, and group membership. I think that these conditions should be tested to ensure users cannot access attachments after their permissions change.
* **Risk:**
If any of these authorization checks are incorrectly configured, unauthorized users could possibly access private attachments. This could lead to sensitive information being exposed or downloaded without permission.
* **Suggested Mitigation:**
To try to mitigate any risks, I would continue testing attachment authorization with different user roles and permission levels. I would test whether users who leave private channels or lose access to specific messages can still download attachments that they should no longer have access to. Additional automated tests could help verify that authorization remains consistent when permissions change.

**7) CWE-200: Exposure of Sensitive Information to an Unauthorized Actor**
* **Related Threat Model:** Zulip Sign-in, Messaging and Attachments
* **Code Location:** zerver/views/message_edit.py
* **Evidence:**
We examined the get_message_edit_history() function to determine how Zulip protects sensitive message information. The function checks the organization's message edit history visibility policy before allowing access. It also calls access_message() to verify access to the requested message and uses visible_edit_history_for_message() to filter which historical information can be returned.
![Message Edit History](images/CWE200.png)
* **Potential Weakness:**
Although Zulip has security controls in place, the protection of message edit history depends on multiple functions working correctly. If message access permissions or visibility policies are not enforced correctly, users could potentially view historical message content that they should not have access to.
* **Risk:**
If these checks fail, sensitive information contained in previous versions of messages could be exposed. This could be very dangerous if a user edited a message to remove confidential information.
* **Suggested Mitigation:**
Continue testing message edit history access with different user roles and organization visibility settings. I would also verify that users cannot access message histories that they are not authorized to view and that restricted historical content is properly filtered.

**AI Note:** I used ChatGPT to identify CWEs based on the CodeQL results.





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
- [CodeQL](reports/CodeQL.md)
- [Semgrep](reports/Semgrep.md)
- [Bandit](reports/Bandit.md)
  
AI Usage: Asked ChatGPT To create separate markdown reports for each scan. I also asked for help with mapping CWE's to findings in the automated scans. 

### Summary of Key Findings (CWE Mappings, Risk Levels, etc.)  
everyone add a section based on there part

* CWE Mapping: CWE-862: Missing Authorization
  * **Risk level:** Low, based on review of source code this component checks more permissions before allowing role changes. That is only negative if the name of user is changed to allow access so since the 'full name' function passes through more checks seems to be a positive outcome. 
  * **Key findings:** The impact of authorization checks are huge and if one is missing, could modify another user's account privileges to need to access any information needed. To note, this could be a bigger issue if no additional testing is done to analyze permissions checks more regularly through all aspects when looking at authorization.  

* [CWE-532 Insertion of Sensitive Information into Log File](https://cwe.mitre.org/data/definitions/532.html)
  * **Risk level:** Low and accepted in the case of Zulip, after looking at the examples that CodeQL came back with, most of the true positives came from management commands that required admin shell access. In the case where an attacker managed to get admin shell access, they would be able to print users' email addresses, API keys, but not the passwords due to the SALT point discussed in the earlier finding.  
  * **Key findings:** Most findings for this CWE ended up being false positives. There were a total of 24 findings and 14 ended up being false positives. 3 involved production code logging identifiers or emails, 4 were management commands, and 3 were in test code.  

* CWE-327 – Use of a Broken or Risky Cryptographic Algorithm 
  * **Risk level:** High according to Bandit and CodeQl. Some parts of the Zulip application are using SHA-1 which is a weak hashing algorithm. If the system depends on different user objects producing different hashes, to user’s objects producing the same hash could cause serious security issues.  
  * **Key findings:** Zulip uses this hashing algorithms to turn email address into cache keys so that user and bot profiles can be accessed quicker. We still need to confirm if hash collisions occur in the app during runtime to accurately assess this finding. 

* CWE- 778 – Insufficient Logging
  * **Risk level:** Low because this command requires server access and the main risk focuses on whether the change is traceable. 
  * **Key findings:** When someone grants or removes permissions to create users, Zulip records the affected account, the changed and the time. However, it leaves out who made the change. If multiple people manage the server, the log would not be able to identify who made the change. Recording who made the change would resolve this issue and ensure non-repudiation.  

* CWE- 89 – SQL Injection 
  * **Risk level:** High according to the Semgrep report. Semgrep rated 49 SQL alerts as high. However, after looking at the code, this finding could be rated a low risk because of how Zulip’s code for messaging is implemented. 
  * **Key findings:** SQL injections occur when unauthorized data is interpreted as SQL code instead regular of data. This vulnerability could allow unauthorized users to read or change data they should not have access to. The flagged Zulip code only allows the user to click the Mark as Read button for messages. This only triggers the instructions that are already written in the code. It does not allow the user to input data that could make changes to the database. More review is still needed.
 
* CWE-200: Exposure of Sensitive Information to an Unauthorized Actor
  * **Risk level:** Low. Zulip has multiple security checks to prevent unauthorized users from viewing message edit history. The function checks the organization's visibility policy and verifies message access before returning historical content. No confirmed vulnerability was identified during our review.
  * **Key findings:** Our review showed that Zulip uses authorization checks and visibility policies to protect sensitive message information, but these protections depend on everything working correctly. If these checks fail, users could potentially access previous versions of messages containing confidential information. We think that additional testing is needed to help make sure that message history remains protected across different user roles and permission settings.

* CWE Mapping: CWE-863: Incorrect Authorization
  * **Risk level:** Low. The attachment access functions check file ownership, channel membership, and user permissions before allowing access. These checks help prevent unauthorized users from downloading private attachments.
  * **Key findings:** Zulip has multiple authorization checks to protect uploaded files, but because attachment access depends on different permissions and channel settings, additional testing would be useful to make sure users cannot access files they are not authorized to view.



### OSS Project Pull Requests, Issues, Discussions  
As far as committing to any issues, our team didn't find any issues or discussions we felt comfortable enough with to comment on or open a new issue or provide any updated code or documentation. Zulip is steadily growing and has a fairly large code and user base with just over 1,000 open issues. If we were to make any contribution to Zulip now or in the future, we would try to find something in the authentication or account access section as I feel that is where we spent most of our time working.  
  
## Collaboration  
Payten - I started out the project by emphasizing picking the correct review strategy for our specific project architecture. This then led the team to looking at past mis-use, assurance, and threat modeling from there sections. Next, each looked at what weakness each claim or case brought and analyzed how the code played a huge part in terms of design of overall security mechanisms. I also then explained how the code review helped anticipated challenge of code review. Most times challenges arise or ones you did not knew existed until experimenting with factors and looking at what is given in terms of source code. Since the use of scanning tool saved overall time that helped get to needed files faster to then explore those instead of going through thousands of resources to finally answer question at hand. Lastly, I added a CWE-862 about missing authorization that connected to my assurance case of authorization issues. The overall source code looked strong, but the lack of constant permissions checks will be a negative impact for Zulip if not implemented sooner than later.  
  
Tyler - I worked with Michael on verifying the Semgrep results were accurate by running the same test he ran. We had to spin up VMs to run the automated code scan but after getting those spun up and running the tests, we ended up getting the same results and same number of findings. After this, I got the CodeQL test running and started looking into the results of that scan. I then worked on documenting my findings after the scan and understanding how to navigate the Zulip codebase with the help of AI while looking through the CodeQL results. I have also spent some time looking at and documenting what CWE-532 is and the risk associated with it.  

Kauser Fatima - Initially, I felt uncertain about how to approach the code review, even with CodeQL results available. I struggled to connect the scan findings and relevant CWEs to our previous security diagrams. After examining the notification scenario, I focused on CWE-924 and CWE-770. Through this assignment, I learned how automated tools can guide manual investigation and how important it is to distinguish confirmed vulnerabilities from potential weaknesses and existing security controls. Overall, I found it useful to connect our assurance cases and threat models to actual source code and better understand how security mechanisms are implemented.

Michael - I conducted a manual code review for findings that applied to CWE-778 (Insufficient Logging) and mapped CWE-223 (Omission of Security Relevant Information). I also worked with Tyler on some of the automated scans as well. This assignment showed me how through a code review can and should be. I do code reviews at work, but I was surprised by how much deeper I had to go for this assignment. At work, we mostly review findings from automated scans, so I don’t usually spend as much time going through the code myself. I think automated scans are extremely helpful, and reviewing the code manually gave me a better understanding of how Zulip works. It also taught me more things I should look out for when conducting code reviews in the future.

Tamir - After my team ran the automatic and manual code reviews, I connected those findings to our previous threat modeling work. I focused on CWE-863 and CWE-200 to investigate how Zulip protects attachments and messages. I thought that the best route to take was to examine the actual functions responsible for checking permissions and controlling access to sensitive information. This assignment helped me understand that identifying existing security controls and understanding how they work is just as important as finding potential vulnerabilities.
