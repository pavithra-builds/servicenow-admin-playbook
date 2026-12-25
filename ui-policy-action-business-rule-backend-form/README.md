# UI Policy + UI Policy Action + Business Rule in ServiceNow

## 1. Project Overview

This project demonstrates how to use a UI Policy, UI Policy Action, and Business Rule in ServiceNow to make the Description field mandatory for P4 (Low Priority) Incidents.

The UI Policy validates the form on the client side, while the Business Rule provides server-side validation when the record is saved.

## 2. Scenario Practiced

**Scenario:** P4 Incident

**Business Requirement:**

When the Incident Priority is P4 (Low), the Description field must be mandatory.

## 3. Technologies Used

- ServiceNow Incident Management
- UI Policy
- UI Policy Action
- Business Rule
- JavaScript

## 4. UI Policy Configuration

Create a UI Policy on the Incident table.

| Configuration | Value |
|---|---|
| Table | Incident |
| Short Description | P4 Incident - Description Mandatory |
| Active | True |
| Condition | Priority is 4 - Low |
| On Load | True |

**Purpose:**

When the Incident Priority is P4 (Low), the UI Policy makes the Description field mandatory.

## 5. UI Policy Action Configuration

Create a UI Policy Action for the Description field.

| Field | Value |
|---|---|
| Field Name | Description |
| Mandatory | True |
| Visible | True |
| Read-only | Leave unchanged |

**Expected Behavior:**

When Priority is P4 (Low), the Description field becomes mandatory on the Incident form.

## 6. Business Rule Configuration

Create a Business Rule on the Incident table to validate the Description field on the server side.

**Purpose:**

The Business Rule checks whether the Description field is empty when the Incident Priority is P4.

**Suggested Configuration:**

| Configuration | Value |
|---|---|
| Table | Incident |
| When | Before |
| Insert | True |
| Update | True |
| Condition | Priority is 4 - Low AND Description is empty |

### Business Rule Script

```javascript
(function executeRule(current, previous /*null when async*/) {

    if (current.priority == '4' && current.description.nil()) {
        gs.addErrorMessage('Description is mandatory for P4 incidents.');
        current.setAbortAction(true);
    }

})(current, previous);
```

**Script Explanation:**

- `current.priority == '4'` checks whether the Incident Priority is P4.
- `current.description.nil()` checks whether Description is empty.
- `gs.addErrorMessage()` displays an error message.
- `current.setAbortAction(true)` prevents the record from being saved.

## 7. Important Learning From Testing

During testing, the Business Rule error message did not appear as expected.

The important concepts learned were:

- UI Policy validates the form on the client side.
- Business Rules execute on the server when a save request reaches the server.
- Both can enforce the same requirement without necessarily conflicting.
- A UI Policy is useful for immediate user feedback.
- A Business Rule provides additional server-side validation.

## 8. Testing and Validation

1. Open the Incident form.
2. Set Priority to P4 (Low).
3. Check whether Description becomes mandatory.
4. Try submitting the Incident without entering a Description.
5. Verify that the UI Policy prevents submission.
6. Test the Business Rule separately and verify server-side validation.
7. Enter a Description and submit the Incident.

## 9. Important Notes

- UI Policy is suitable for client-side form behavior.
- Business Rules are useful for server-side validation.
- A UI Policy alone does not guarantee validation for records created through APIs or other server-side processes.
- The Business Rule must be configured and tested correctly to enforce the requirement on the server.
- If the UI Policy already provides the required form behavior, an additional Business Rule may not always be necessary.

## 10. Result

Successfully practiced UI Policy, UI Policy Action, and Business Rule configuration in ServiceNow.

Learned the difference between client-side form validation and server-side record validation using a P4 Incident scenario.
