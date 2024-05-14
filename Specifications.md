# Evolution specifications

## Users

### Participant (respondent)
* Participants should have limited access to only their assigned questionnaire
* We can generate unique, time-limited access tokens for each participant
* Tokens can be sent via email or SMS, and used for authentication instead of traditional username/password
* Participant tokens should expire after a set period or once the questionnaire is submitted or when the survey end date is reached

### Interview Admin
* Admins require the highest level of access and permissions
* Implement a secure login process with strong password requirements and two-factor authentication (2FA)
* Use role-based access control (RBAC) to define and manage admin permissions
* Log and audit all admin actions for accountability and security monitoring
* Consider implementing IP whitelisting or VPN requirements for admin access

### Systems Admin
* Admins require the highest level of access and permissions
* Implement a secure login process with strong password requirements and two-factor authentication (2FA)
* Use role-based access control (RBAC) to define and manage admin permissions
* Log and audit all admin actions for accountability and security monitoring
* Consider implementing IP whitelisting or VPN requirements for admin access

### Validator
* Validators need access to the validation interface and the ability to modify respondent interviews
* Use a secure login process similar to admins, with password complexity and 2FA
* Define specific validator roles and permissions using RBAC
* Restrict validators to only access interviews assigned to them for validation
* Implement auditing and change tracking for all validator actions on interviews

### Interviewer
* Interviewers require access to start new interviews or modify existing ones on behalf of respondents
* Implement a secure login process with password complexity and 2FA
* Define interviewer roles and permissions using RBAC
* Assign interviewers to specific interviews or respondents
* Log and audit all interviewer actions, including starting, modifying, and submitting interviews