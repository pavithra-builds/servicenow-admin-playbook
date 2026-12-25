# Create UI Policy and Action for Variables on Front-End Form in ServiceNow

## 1. Project Overview

This project demonstrates the configuration of a ServiceNow Catalog Item named **IT Equipment Request** using Catalog Variables, Variable Sets, Catalog UI Policies, UI Policy Actions, Client Scripts, and UI Actions.

The objective is to control variable visibility, set default values, make fields read-only, display messages, and update records based on user interactions and conditions.

## 2. Catalog Item Configuration

Created a Catalog Item named **IT Equipment Request**.

Configurations:
- Created Request Type variable.
- Created Department variable.
- Added other required catalog variables.
- Created and configured Variable Sets.

## 3. Catalog UI Policy Configuration

Created a Catalog UI Policy to control variable visibility based on the selected Request Type.

**Condition:**
- When Request Type = New Hardware, software-related variables are hidden.

### Catalog UI Policy Action

- Configured variable visibility.
- Made a selected variable read-only.
- Controlled front-end catalog form behaviour based on the UI Policy condition.

## 4. Client Script Configuration

Practised different types of Catalog Client Scripts to control front-end form behaviour.

### onLoad Client Script
- Set the Department field default value to IT Support.
- Made the Department field read-only.

### onChange Client Script
- Configured a condition to check whether Priority = P2.
- Displays an informational message when the selected priority is P2.

### onSubmit Client Script
- Displays a "Request submitted" message when the user submits the request.

## 5. UI Action Configuration

Created a UI Action named **Mark Fulfilled**.

### UI Action Condition
- Configured the button to display when State = Work in Progress.

### UI Action Script
- Updates the record state.
- Displays a confirmation message.
- Redirects the user back to the record.

## 6. Technologies and Concepts Used

- ServiceNow Service Catalog
- Catalog Variables
- Variable Sets
- Catalog UI Policies
- Catalog UI Policy Actions
- Catalog Client Scripts
- UI Actions
- JavaScript

## 7. Project Outcome

Successfully practised configuring dynamic catalog forms and record-level UI actions in ServiceNow.

Implemented conditional variable visibility, read-only fields, default values, informational messages, and record updates using Catalog UI Policies, Client Scripts, and UI Actions.

## 8. Implementation Summary

| Concept | What I Practised |
|---|---|
| Catalog Item | Created IT Equipment Request |
| Catalog Variables | Created Request Type, Department and other variables |
| Variable Set | Created and configured Variable Sets |
| Catalog UI Policy | Hid software-related variables when Request Type = New Hardware |
| Catalog UI Policy Action | Configured variable visibility and made a variable read-only |
| onLoad Client Script | Set Department = IT Support and made it read-only |
| UI Action | Created Mark Fulfilled button |
| UI Action Condition | Displayed button when State = Work in Progress |
| UI Action Script | Updated state, displayed message and redirected to record |
| onChange Client Script | Displayed message when Priority = P2 |
| onSubmit Client Script | Displayed "Request submitted" message |


