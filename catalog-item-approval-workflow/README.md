# Create Catalog Item with Approval Workflow in ServiceNow

## Project Overview

This project demonstrates how to create a ServiceNow Catalog Item for a Mobile Request with variables, Catalog UI Policies, and an approval workflow using Flow Designer.

When a user submits a Mobile Request, the request goes through an approval process. If approved, a Catalog Task is automatically created. Once the Catalog Task is closed, the requested item's state is updated to Closed.

## 1. Catalog Item Configuration

Created a new Catalog Item named **Mobile Request** with the following variables:

| Variable | Description |
|---|---|
| Device Type | Select the mobile device type |
| Accessory | Select the required accessory |
| Carrier Plan | Select the required carrier plan |

## 2. Catalog UI Policy Configuration

Created a Catalog UI Policy to control the visibility of variables dynamically.

**Condition:**
- When the user selects Tablet as the Device Type, the Carrier Plan variable is hidden.

**UI Policy Action:**
- Configured the Carrier Plan variable visibility based on the selected device type.

This improves the user experience by displaying relevant fields based on the user's selection.

## 3. Flow Designer Configuration

Created a Flow Designer workflow to automate the Mobile Request approval process.

**Flow Steps:**

1. **Trigger:** When a Mobile Request Catalog Item is submitted.
2. **Ask for Approval:** Send the request for approval.
3. **Approval Condition:** Check whether the request is approved.
4. **Create Catalog Task:** If approved, automatically create a Catalog Task linked to the request item.
5. **Update Record:** Once the Catalog Task is closed, update the Requested Item (RITM) state to Closed.

## 4. Workflow Summary

```text
Mobile Request Submitted
          |
          v
    Ask for Approval
          |
          v
    Approval Decision
          |
     +----+----+
     |         |
  Approved   Rejected
     |
     v
 Create Catalog Task
     |
     v
 Task Linked to RITM
     |
     v
 Catalog Task Closed
     |
     v
 Update RITM State
     |
     v
       Closed
```

## 5. Key Features

- Created a custom Service Catalog Item.
- Configured catalog variables.
- Implemented Catalog UI Policy for dynamic variable visibility.
- Automated the approval process using Flow Designer.
- Created Catalog Tasks automatically after approval.
- Linked Catalog Tasks with the Requested Item.
- Updated the Requested Item state after task closure.

## 6. Technologies Used

- ServiceNow Service Catalog
- Catalog Variables
- Catalog UI Policies
- Flow Designer
- Approval Management
- Catalog Tasks
- Requested Item (RITM)

## 7. Project Outcome

Successfully implemented a Mobile Request Catalog Item with dynamic variable visibility and an automated approval workflow.

The project demonstrates practical knowledge of ServiceNow Service Catalog configuration, approval automation, task creation, and record updates using Flow Designer.

