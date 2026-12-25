# Task 05: Update Asset Using REST API in ServiceNow

## Objective

To update an existing hardware asset record in ServiceNow using REST API Explorer and the Table API PATCH method.

## Tools & Technologies

- ServiceNow
- REST API Explorer
- Table API
- HTTP PATCH Method
- JSON
- Hardware Asset Table (`alm_hardware`)

## Asset Information

| Field | Value |
|---|---|
| Asset Tag | P1000104 |
| Target Table | alm_hardware |
| Previous Cost | 1200 |
| Updated Cost | 900 |
| HTTP Method | PATCH |

## Steps Performed

1. Opened REST API Explorer in ServiceNow.
2. Selected Table API.
3. Selected PATCH as the HTTP method.
4. Specified the target table as `alm_hardware`.
5. Identified the existing asset record using its `sys_id`.
6. Prepared the JSON request body to update the asset cost.
7. Executed the PATCH request.
8. Checked the API response.
9. Navigated to the `alm_hardware` table.
10. Verified that the asset cost was updated to 900.

## REST API Configuration

**HTTP Method:** PATCH

**Target Table:** `alm_hardware`

**Endpoint:**

`/api/now/table/alm_hardware/{sys_id}`

Replace `{sys_id}` with the actual asset record sys_id.

## JSON Request Body

```json
{
  "cost": "900"
}
```

## Expected Result

The existing asset record should display the updated cost of 900.


## Key Learning

- Practiced updating existing asset records using REST API.
- Learned to use the PATCH method.
- Understood how to identify records using sys_id.
- Practiced sending JSON request bodies.
- Learned how to update individual fields through the Table API.
- Verified updated asset information in ServiceNow.

## Result

Successfully practiced updating an existing hardware asset's cost from 1200 to 900 using ServiceNow REST API Explorer.
