# Task 02: Update User Records Using GlideRecord in Fix Scripts

## Objective
To retrieve and update two user records in ServiceNow using GlideRecord within a Fix Script.

## Tools & Technologies
- ServiceNow
- GlideRecord
- Fix Scripts
- JavaScript
- User Table (`sys_user`)

## Steps Performed

1. Identified two sample user records in the User table.
2. Created a Fix Script to access the User table using GlideRecord.
3. Used `addQuery()` to filter the required user records.
4. Executed the query using `query()`.
5. Used `while (gr.next())` to iterate through the matching records.
6. Used `getValue()` to retrieve the username and existing email address.
7. Used `setValue()` to assign the new email address.
8. Used `update()` to save the changes.
9. Used `gs.print()` to verify the records before and after updating.

## Script

See the GlideRecord Fix Script used for this task in the code section of this documentation.

## Screenshots

### 1. User Records Before Update

![Users Before Update](screenshots/users-before-update.png)

### 2. Fix Script

![GlideRecord Fix Script](screenshots/fix-script.png)

### 3. User Records After Update

![Users After Update](screenshots/users-after-update.png)

## Key Learning

- Learned how to retrieve records using GlideRecord.
- Understood how `addQuery()` and `query()` work.
- Practiced updating user records using `setValue()` and `update()`.
- Learned how to verify script execution using `gs.print()`.

## Result

Successfully retrieved and updated two sample user records in the ServiceNow User table using GlideRecord in a Fix Script.
