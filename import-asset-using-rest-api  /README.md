# Task 03: Import Hardware Asset Using REST API in ServiceNow

## Objective

To create a new hardware asset record in ServiceNow using the built-in REST API Explorer and Table API.

## Tools & Technologies

- ServiceNow
- REST API Explorer
- ServiceNow Table API
- HTTP POST Method
- JSON (JavaScript Object Notation)
- Hardware Asset Table (`alm_hardware`)

## Steps Performed

1. Navigated to REST API Explorer in ServiceNow.
2. Selected the Table API to interact with ServiceNow database records.
3. Selected the HTTP POST method to create a new asset record.
4. Specified the target table as `alm_hardware`.
5. Manually entered the asset details in JSON format in the request body.
6. Executed the REST API request.
7. Checked the API response to verify that the request was successful.
8. Navigated to the Hardware Asset table (`alm_hardware`).
9. Verified that the newly created asset record was available in the table.

## REST API Configuration

| Configuration | Details |
|---|---|
| Tool | REST API Explorer |
| API Type | Table API |
| HTTP Method | POST |
| Target Table | alm_hardware |
| Request Format | JSON |
| Operation | Create a new asset |

## Sample Asset Information

| Field | Value |
|---|---|
| Asset Tag | P1000104 |
| Cost | 1200 |

## Request Body

Asset details were manually entered in JSON format using the REST API Explorer.

Example:

```json
{
  "cost": "1200"
}
```

## Screenshots

### 1. REST API Explorer Configuration
Screenshot showing:
- REST API Explorer
- Table API selection
- POST method
- Target table

### 2. JSON Request Body

Screenshot showing the manually entered asset details in JSON format.

### 3. API Execution Response

Screenshot showing the response after executing the POST request.

### 4. Created Asset Record

Screenshot showing the newly created asset in the `alm_hardware` table.

## Key Learning

- Learned how to use the built-in ServiceNow REST API Explorer.
- Understood how to work with the ServiceNow Table API.
- Practiced creating records using the HTTP POST method.
- Learned how to manually prepare JSON request data.
- Understood how REST API requests interact with ServiceNow tables.
- Verified newly created records in the Hardware Asset table.

## Result

Successfully created a new hardware asset record in the ServiceNow `alm_hardware` table using REST API Explorer and the HTTP POST method.

