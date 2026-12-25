# Create a Notification in Workflow to Fire on an Event

## 1. Project Overview

This project demonstrates how to send an automatic email notification when a Change Request is approved through a ServiceNow Flow Designer workflow.

When the approval is successful, the workflow fires a custom event. An event-based email notification listens for that event and sends an email to the **Assigned To** user.

## 2. Requirement

When a Change Request is approved through a workflow, automatically send an email notification to the Assigned To user.

## 3. Technologies Used

- ServiceNow Flow Designer
- Approval Action
- Event Registry
- Fire Event Action
- Email Notification

## 4. Workflow Configuration

**Flow Name:** Change Request Approval Notification

**Trigger:** Change Request Created

### Steps

1. Open Flow Designer.
2. Create a new flow.
3. Select **Change Request Created** as the trigger.
4. Add the **Ask For Approval** action.
5. Configure the approver and approval rule.
6. Add an **If** condition to check whether Approval is Approved.
7. Inside the Approved branch, add the **Fire Event** action.
8. Select the registered event and the Change Request record.
9. Activate the flow.

## 5. Event Registry Configuration

Register a custom event in the Event Registry.

**Event Name:**

`change.approved.notify`

The registered event is used by the workflow and email notification.

## 6. Fire Event Configuration

Inside the Approved branch of the workflow:

- Add the Fire Event action.
- Select the event name: `change.approved.notify`.
- Select the Change Request record as the event record.

When the approval condition is met, the workflow triggers this event.

## 7. Email Notification Configuration

Create a new email notification.

**Configuration:**

| Field | Value |
|---|---|
| Table | Change Request |
| Send When | Event is fired |
| Event Name | `change.approved.notify` |
| Recipient | Assigned To |

The notification generates and sends an email when the registered event is fired.

## 8. Testing and Validation

1. Activate the flow.
2. Create a new Change Request.
3. Submit the request for approval.
4. Approve the Change Request.
5. Verify that the workflow fires the custom event.
6. Check the event in the Event Log.
7. Verify the generated email in the Email Outbox.
8. Confirm that the Assigned To user receives the notification.

## 9. Important Notes

- No Business Rule is required for this implementation.
- The Event Registry must contain the correct event name.
- The Fire Event action and Email Notification must use the same event name.
- Ensure the Assigned To field contains a valid user.
- The flow must be activated before testing.

## 10. Result

Successfully configured an event-based email notification using ServiceNow Flow Designer.

When a Change Request is approved, the workflow fires the custom event `change.approved.notify`, and the email notification sends an email to the Assigned To user.
