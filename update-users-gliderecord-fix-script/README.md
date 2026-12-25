## Task 02: Fetch and Update User Records Using GlideRecord

# Objective

To retrieve two user records and update their email addresses using GlideRecord in ServiceNow Fix Scripts.

# Tools & Technologies

ServiceNow

GlideRecord

Fix Scripts

JavaScript

User Table (sys_user)

# Steps Performed

# Part 1: Fetch User Records

Created a GlideRecord object for the User table (sys_user).

Used addQuery() with the IN operator to filter two specific usernames.

Executed the query using query().

Used while (gr.next()) to iterate through the matching records.

Used getValue() to retrieve usernames and existing email addresses.

Displayed the retrieved information using gs.print().

# Part 2: Update User Records

Retrieved the two user records using GlideRecord.

Used if and else if conditions to identify each username.

Used setValue() to assign the new email addresses.

Used update() to save the changes.

Used a counter variable to track the updated records.

Displayed the final update count using gs.print().

# Key Learning

Learned to retrieve records using GlideRecord.

Practiced filtering records using addQuery() and the IN operator.

Understood how query() and next() work.

Practiced retrieving field values using getValue().

Learned to update records using setValue() and update().

Used conditional statements to update specific records.

Verified execution using gs.print().

# Result

Successfully practiced retrieving two user records and updating their email addresses using GlideRecord in a ServiceNow Fix Script.
