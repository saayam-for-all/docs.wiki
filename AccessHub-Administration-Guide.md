**_This document is strictly intended for Admins managing AccessHub service access requests._**


### AccessHub Request Dashboard

To view and manage incoming AccessHub requests, please use the following link:

[AccessHub Sheet](https://docs.google.com/spreadsheets/d/1Ej3ssOvzVsUmKPps3S3yEsUOPg7OTiiuoUB1DBvMRKc/edit?resourcekey=&gid=772055374#gid=772055374)

> **Note**: If you are a new admin and cannot access the sheet, please contact the **HR team** to obtain the required Google Sheet permissions.

---

### Admin Processing Instructions

1. **Add Comments for Every Action Taken**

   * Right-click the cell in the **Timestamp** column of the request you’re processing.
   * Select **"Comment"** and briefly describe what action was taken (e.g., "Access granted to AWS Dev role", "Requested additional info").

2. **Refer to Previous Requests**

   * You may review past requests to understand how similar scenarios were handled.

3. **Handling Admin Access Requests for Others**
   If you assist someone in receiving **Admin-level access**, follow these security steps:

   * Collect valid **ID proof** (e.g., **EAD**, **Visa copy**, or equivalent).
   * Upload the document to the secure S3 location:
     `s3://saayam-virginia-private/Administrators (ID Docs) - Do Not Delete/`
   * Once uploaded, proceed to grant access.

---

### Supporting New Joiners

Before granting access or offering assistance to a new joiner:

* Confirm that the individual has joined the official **Saayam Organization WhatsApp Group**.
* If they haven’t, **ask them to contact the HR team** to be added to the group before proceeding.

---

### Unclear or Incomplete Requests

If the request lacks sufficient details:

* Instruct the requestor to **first join their respective team** and **gather necessary information**.
* Only after they are aligned with their team should they reach out to **Admins** for access assistance.

---

### Final Notes

* Always prioritize **security and documentation** during access provisioning.
* Follow up with the **DevSecOps PM or Team Leads** for any high-priority or escalated cases.

---

How to create a user or assign a user in an organization: https://github.com/saayam-for-all/docs/wiki/Add-user-to-GitHub-organization

How to create a user in AWS and assign a user group: https://github.com/saayam-for-all/docs/wiki/Create-AWS-IAM-User

How to create an email account in cPanel: https://github.com/saayam-for-all/docs/wiki/How-to-Create-an-Email-Account-in-cPanel