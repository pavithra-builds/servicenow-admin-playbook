# ServiceNow Admin Playbook
Hands-on ServiceNow administration: 12 tasks, explained step by step.
## Contents
1. [User Import](#1-user-import)
2. [Bulk User Update](#2-bulk-user-update)
3. [Asset Import](#3-asset-import)
4. [Bulk Asset Update](#4-bulk-asset-update)
5. [Catalog Item with Variables and Workflow](#5-catalog-item-with-variables-and-workflow)
6. [UI Policies and Actions (Front End)](#6-ui-policies-and-actions-front-end)
7. [UI Policies and Actions (Back End)](#7-ui-policies-and-actions-back-end)
8. [Flow Designer Automation](#8-flow-designer-automation)
9. [Notifications Triggered by Business Rules](#9-notifications-triggered-by-business-rules)
10. [Notifications Triggered from Workflows](#10-notifications-triggered-from-workflows)
11. [Spreadsheet Validation and Import Preparation](#11-spreadsheet-validation-and-import-preparation)
12. [Data Import and Transform Maps](#12-data-import-and-transform-maps)

---

## 1. User Import

**Goal:** Load multiple users into ServiceNow from a spreadsheet.

**Steps:**
1. Prepared the Excel file with user details.
2. Loaded the file using System Import Sets > Load Data.
3. Created a transform map to the User table (sys_user).
4. Mapped the fields and set a coalesce field to avoid duplicates.
5. Ran the transform and checked the user records.

**Screenshot:**

<img width="578" height="302" alt="image" src="https://github.com/user-attachments/assets/35905ec7-b71e-4166-8a53-f0958a319501" />

