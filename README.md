# ServiceNow Admin Playbook
Hands-on ServiceNow administration: 12 tasks, explained step by step.
## Contents
1. User Import
2. Bulk User Update
3. Asset Import
4. Bulk Asset Update
5. Catalog Item with Variables and Workflow
6. UI Policies and Actions (Front End)
7. UI Policies and Actions (Back End)
8. Flow Designer Automation
9. Notifications Triggered by Business Rules
10. Notifications Triggered from Workflows
11. Spreadsheet Validation and Import Preparation
12. Data Import and Transform Maps

---

## 1. User Import

**Goal:** Load multiple users into ServiceNow from a spreadsheet.

**Steps:**
1. Prepared the Excel file with user details.
2. Loaded the file using System Import Sets > Load Data.
3. Created a transform map to the User table (sys_user).
4. Mapped the fields and set a coalesce field to avoid duplicates.
5. Ran the transform and checked the user records.

**Screenshots:**

**Result:** Users were created in ServiceNow with the correct details.
