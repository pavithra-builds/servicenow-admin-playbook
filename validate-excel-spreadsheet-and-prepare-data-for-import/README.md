# Validate Excel Spreadsheet and Prepare Data for Import in ServiceNow

## 1. Project Overview

This project demonstrates how to validate an Excel spreadsheet, prepare the data, and import it into ServiceNow using Import Sets and Transform Maps.

The imported data is transformed into the appropriate target table using field mapping.

## 2. Objective

- Validate Excel spreadsheet data before importing.
- Identify missing and incorrect values.
- Prepare the spreadsheet in the required format.
- Import Excel data into ServiceNow.
- Transform the imported records into the target table.
- Verify the imported records.

## 3. Technologies Used

- ServiceNow
- Microsoft Excel
- Import Sets
- Data Sources
- Transform Maps
- Field Mapping

## 4. Excel Spreadsheet Preparation

Prepare an Excel spreadsheet containing the required fields.

Example:

| Number | Short Description | Priority | State |
|---|---|---|---|
| INC1001 | Login issue | 2 - High | New |
| INC1002 | Network issue | 3 - Moderate | In Progress |
| INC1003 | Email issue | 4 - Low | New |

**Validation Checks:**

- Verify that column names are correct.
- Check for missing mandatory values.
- Remove duplicate records where necessary.
- Verify that field values match the expected format.
- Ensure that priority and state values are valid.
- Save the spreadsheet in Excel format (.xlsx).

## 5. Create a Data Source

1. Navigate to **System Import Sets → Data Sources**.
2. Click New.
3. Enter a suitable Data Source Name.
4. Select the Import Set Table format.
5. Select Excel as the file format.
6. Upload the prepared Excel spreadsheet.
7. Submit the Data Source.
8. Load the data into the Import Set Table.

## 6. Import Set Table

The Import Set Table temporarily stores the uploaded spreadsheet data.

After uploading:

1. Open the Import Set.
2. Verify that the spreadsheet rows were loaded.
3. Check the imported field values.
4. Identify any incorrect or missing data.

## 7. Create a Transform Map

A Transform Map defines how data moves from the Import Set Table to the target ServiceNow table.

Configuration:

- Select the source Import Set Table.
- Select the appropriate target table.
- Create the Transform Map.
- Configure field mappings.
- Set coalesce fields if required to identify existing records.

## 8. Field Mapping

Map the source spreadsheet columns to the corresponding target table fields.

| Source Field | Target Field |
|---|---|
| Number | Number |
| Short Description | Short Description |
| Priority | Priority |
| State | State |

Ensure that the source and target fields have compatible data types and valid values.

## 9. Run Transform

1. Open the created Transform Map.
2. Review the field mappings.
3. Click Transform.
4. Execute the transformation.
5. Check the Transform History.
6. Verify whether records were successfully inserted or updated.

## 10. Testing and Validation

- Verify that the Excel file uploaded successfully.
- Check the Import Set Table records.
- Verify the Transform Map field mappings.
- Run the Transform process.
- Check the target table for imported records.
- Review Import Set and Transform History for errors.

## 11. Important Notes

- Always validate spreadsheet data before importing.
- Use the correct target table.
- Ensure field mappings are configured properly.
- Use coalesce when duplicate prevention or record matching is required.
- Review import errors before completing the process.
- Test with a small sample spreadsheet before importing large datasets.

## 12. Result

Successfully practiced Excel spreadsheet validation, Import Set creation, Transform Map configuration, field mapping, and data transformation in ServiceNow.

This project demonstrates the process of preparing external spreadsheet data and importing it into the appropriate ServiceNow table.
