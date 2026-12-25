# Fire Email Notification Using Business Rule in ServiceNow

## Project Overview

This project demonstrates how to automatically fire an email notification when an Emergency Change Request is created in ServiceNow using a Business Rule, Event Registry, and Email Notification.

The Emergency Change Request is also automatically assigned to the Change Management Group.

## 1. Table

- **Table:** Change Request

## 2. Condition

- When a new Emergency Change Request is created.
- The Business Rule executes when the specified condition is met.

## 3. Business Rule Configuration

- Created a Business Rule on the Change Request table.
- Configured it to run after record insertion.
- Used an After Business Rule to fire the event after record creation.

## 4. Event Registry

- Created a custom event for Emergency Change notifications.
- **Event Name:** `change.emergency.created`

## 5. Business Rule Script

The following script automatically assigns the Emergency Change Request to the Change Management Group and fires the custom event.

```javascript
(function executeRule(current, previous /*null when async*/) {

    current.assignment_group.setDisplayValue('Change Management');
    gs.eventQueue('change.emergency.created', current, '', '');

})(current, previous);
```

**Script Explanation:**

| Script | Meaning |
|---|---|
| `current.assignment_group.setDisplayValue()` | Assigns the request to the Change Management Group |
| `gs.eventQueue()` | Fires the custom event |
| `current` | Passes the current Change Request record |

## 6. Email Notification

- Created an Email Notification triggered by the custom event.
- Configured the notification to fire an email when the event is triggered.
- Event name: `change.emergency.created`

## 7. Notification Recipients

Configured the following recipients:

- Change Management Group
- Requested By user

## 8. Automatic Assignment

When an Emergency Change Request is created, the Business Rule automatically assigns it to the Change Management Group.

## 9. Validation and Testing

Verified the implementation using:

1. **System Logs → Events:** Checked whether the custom event was generated.
2. **System Mailboxes → Outbound:** Checked whether an email was generated.
3. **Notification Configuration:** Verified the notification recipients.
4. **Email Inbox:** Confirmed that notification emails were received.
5. **Change Request Record:** Verified that the request was assigned to the Change Management Group.


## 10. Important Notes

- Prefer an After Business Rule to fire events after record creation.
- Ensure the notification recipients are configured correctly.
- The event name must match in the Business Rule, Event Registry, and Notification.
- Verify that the Change Management Group exists and is correctly configured.

## 11. Result

Successfully implemented an Emergency Change Request notification workflow in ServiceNow.

When an Emergency Change Request is created:
- It is automatically assigned to the Change Management Group.
- The Business Rule fires the custom event.
- The Email Notification is triggered.
- The configured recipients receive the notification email.
