CDWG-VMware Aria Operations Solution for VSAN Integration Day 2 Operation Collateral

ACCESS PROCEDURE

Step 1 – Access to Aria Ops Admin Console 
Step 2 – Access to Aria Ops UI Console
Step 3 – Access to VCSA with Administrator Privileges
Step 4 – Access to Domain Controller AD Console 

OPERATIONAL PROCEDURE

Step 1 – Login to Aria Ops Admin Console 
Step 2 – Select Next for License Agreement
Step 3 – Apply Product License Key for Aria Operations
Step 4 – Accept the CEIP > Select Next
Step 5 – Summary for Post Deployment Configuration > Select Finish
Step 6 – Login to Aria Operations UI Console
Step 7 – Navigate to Integrations > Select ADD 
Step 8 – Select vCenter
Step 9 – Fill Out vCenter / Cloud Account
Step 10 – Select Validate Connection > Click ADD
Step 11 – Navigate to Administration > Control Panel > Select Authentication Sources
Step 12 – Select ADD
Select 13 – Fill Out Source Display, Source Type > Select Active Directory Option > Add Domain > Credentials with Domain Admin Privileges 
(Recommendation Use Service Account)
Step 15 – Navigate to Administration > Global Settings > User Access > Configure Login Security Banner > Select Activate
Banner Message Format:

Title: DoD-STIG-Security-Hardening-Banner

You are accessing a U.S. Government (USG) Information System that is for USG-authorized use only.
By using this IS (which includes any device attached to this IS), you consent to the following conditions:
· 1.) The USG routinely intercepts and monitors communications on this IS for purposes including, but not limited to, penetration testing, COMSEC monitoring, network operations and defense, personnel misconduct (PM), law enforcement (LE), and counterintelligence (CI) investigations. 2.) At any time, the USG may inspect and seize data stored on this IS. 3.) Communications using, or data stored on, this IS are not private, are subject to routine monitoring, interception, and search, and may be disclosed or used for any USG authorized purpose. 4.) This IS includes security measures (e.g., authentication and access controls) to protect USG interests – not for your personal benefit or privacy. Notwithstanding the above, using this IS does not constitute consent to PM, LE or CI investigative searching or monitoring of the content of privileged communications, or work product, related to personal representation or services by attorneys, psychotherapists, or clergy, and their assistants. Such communications and work product are private and confidential. See User Agreement for details.

Step 16 – Navigate to Operations > Dashboards > All > Configuration > Overview > VSAN Health
Step 17 – Under Dashboards > Recent > Select VSAN Health > Actions > Edit Dashboard > Edit Configuration Name (ie VSAN Health – Pilot 2 Cluster Kit) 
Step 18 – Under Dashboards > Recent > Add to Favorites
Step 19 – Repeat the Process for VSAN Capacity, Configuration and Performance Dashboard
Step 20 – Completed.  Run Validation VSAN Dashboard Data Ingest 
(Recommendation:  Allow 24-48 Hours for Data Ingestion)

Reference KB Article:
https://techdocs.broadcom.com/us/en/vmware-cis/aria/aria-operations/8-18/vmware-aria-operations-configuration-guide-8-18/using-dashboards.html

Collateral Document:
Author – Henry Ruelan (VCAP/VCIX)
Revision Date - 04292025
