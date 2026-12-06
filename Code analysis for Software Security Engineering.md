## Code Review Strategy  
For our code review strategy, we decided to do _scenario-based__ for our manual code review and ___ for our automated code review.  

### What challenges did we expect before starting the code review?  

### How did our code review strategy attempt to address the anticipated challenge?  

## Findings from our Manual Code Review  

Assurance Case: Account Issues
* CWE-862: Missing Authorization --> Claims: 1, 2, 3
C1/SR21: Verify user authorization for profile changes.
C2/SR22: Prevent unauthorized profile changes.
C3/SR23: Admins can restrict profile changes (policy/config).
  
File 1: zerver/views/users.py

The evidence pertaining to these three claims, are based on if another user can modify and make any sort of modifications without proper authorization to do so. The strongest evidence that shows permissions of who is making the request at that moment in time is <img width="600" height="86" alt="Screenshot 2026-12-05 at 6 58 34 PM" src="https://github.com/user-attachments/assets/e5a7d06f-a7c0-44f7-8a4d-27e31e313d39" />





* CWE-117: Improper Output Neutralization for Logs --> Claims: 4 and 5

## Findings from our Automated Code Scanning  

### Summary of Key Findings (CWE Mappings, Risk Levels, etc.)  

### OSS Project Pull Requests, Issues, Discussions  

## Collaboration  
