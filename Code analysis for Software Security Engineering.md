## Code Review Strategy  
For our code review strategy, we decided to do _scenario-based__ for our manual code review and ___ for our automated code review.  

### What challenges did we expect before starting the code review?  
payten
### How did our code review strategy attempt to address the anticipated challenge?  
payten
## Findings from our Manual Code Review  - (Asked chat based on each part that if it can narrow down exact files to look specific CWE and thats how each gathered data accordingly)

Assurance Case: Account Issues 
* CWE-862: Missing Authorization --> Claims: 1, 2, 3
C1/SR21: Verify user authorization for profile changes.
C2/SR22: Prevent unauthorized profile changes.
C3/SR23: Admins can restrict profile changes (policy/config).
  
File 1: zerver/views/users.py

* The evidence pertaining to these three claims, are based on if another user can modify and make any sort of modifications without proper authorization to do so. The strongest evidence that shows permissions of who is making the request at that, is the defined new_email code. Say that user does not have permission, the code will show a authorization error instead of executing to what was tryiig to be chnaged by unaouthorized user.
  
<img width="600" height="86" alt="Screenshot 2026-12-05 at 6 58 34 PM" src="https://github.com/user-attachments/assets/e5a7d06f-a7c0-44f7-8a4d-27e31e313d39" />

* The second evidence gathered from File 1 is a simple yet needed guard rail. This line of code shows that the user who is suppose to be admin(realm), if another user then tries to changes that users role will be rejected by Zulip's request to flag that unauthorized use. Before this snippet of code, in the code it was designed to require that current user has permissions, which is a good sign that provides this section to grant or remove that role if its question by system. 
  
<img width="391" height="50" alt="Screenshot 2026-12-05 at 7 07 03 PM" src="https://github.com/user-attachments/assets/64d5dc16-f8a5-41da-b2b4-b37566beaf0e" />

Weaknesses:
* From looking at this specific files source code, there was a few weaknesses that stood out in terms of claims 1-3 that were trying to answer. First there was a function called to check if anyone changes a user full name and the code does not show if there are any controls in place to check. This can be an issue if an unauthprized user can chnage someones name then through that user they can get access into systems information.
  
<img width="639" height="89" alt="Screenshot 2026-12-05 at 7 15 21 PM" src="https://github.com/user-attachments/assets/305fd947-dbf1-4e89-af0b-7410257c5e94" />

* Another weakness within code is that Zulip does show that it checks for if admin and if its the owner before changing roles. This is good in terms of security, but if they are trying to prevent unauthorized admins to modify outside role then there need to be checks constantly to catch anyone user at any time. 

<img width="635" height="481" alt="Screenshot 2026-12-05 at 7 18 24 PM" src="https://github.com/user-attachments/assets/d6ed12b9-73c1-4c9b-be55-071adfd00ad3" />

* CWE-117: Improper Output Neutralization for Logs --> Claims: 4 and 5
C4/SR24: Validate profile update requests.
C5/SR25: Keep audit log of profile/account changes.

## Findings from our Automated Code Scanning  
who ran code add this piece
### Summary of Key Findings (CWE Mappings, Risk Levels, etc.)  
everyone add a section based on there part 
### OSS Project Pull Requests, Issues, Discussions  

## Collaboration  
