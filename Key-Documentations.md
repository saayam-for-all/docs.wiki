# Welcome to the Key Documentations Wiki!

**Purpose:**

---
<details>
<summary>User Roles & Access Management Overview</summary>

## 1. Role Classification
- Saayam For All classifies roles into two primary categories:

### A. Application Roles

- These are used exclusively for access and functionality within our web and mobile applications.
- Roles include:
    Beneficiaries
    Volunteers
    Stewards
    Admins
    Super Admins
- Each role is granted only the necessary privileges required for their function.
- User-to-role mapping is never done directly. Instead, roles are assigned through user groups in AWS Cognito.

** Application Role Hierarchy & Group Management **

- All new users are placed in the Beneficiaries group by default.
   This group has access aligned with the Beneficiary role.

- Promotion Flow:
   Beneficiaries → Volunteers ---- Users added to the Volunteers group, gaining additional privileges.
   Volunteers → Stewards ---- Selected volunteers are added to the Stewards group.

- External Participants (non-employees) can be part of:
   Beneficiaries
   Volunteers
   Stewards
- Admins and Super Admins are restricted to internal enterprise users only.

### B. Enterprise Roles

- Pertains to employees and select volunteers operating within the internal organization (Org group).
- Enterprise user hierarchy:
   Executives
   Mid-level Managers/Leads
   Enterprise Volunteers
- Enterprise Role Assignments & Privileges
      - Executives: Assigned Super Admin privileges both in the application and AWS Saayam account.
      - Mid-Level Managers/Leads: Assigned to the Admins group in both the application and AWS IAM. Each manager/lead is restricted to managing one specific area in AWS.
      - Enterprise Volunteers: Operate in AWS Saayam without administrative privileges. Considered regular operators.

