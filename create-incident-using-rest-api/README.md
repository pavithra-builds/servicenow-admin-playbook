# Task 04: Create Incident Using REST API in ServiceNow

## Objective

To create a new incident record in ServiceNow using REST API Explorer and the Table API.

## Tools & Technologies

- ServiceNow
- REST API Explorer
- ServiceNow Table API
- HTTP POST Method
- JSON (JavaScript Object Notation)
- Incident Table (`incident`)

## Steps Performed

1. Navigated to REST API Explorer in ServiceNow.
2. Selected the Table API.
3. Selected the HTTP POST method to create a new incident.
4. Specified the target table as `incident`.
5. Manually entered incident details in JSON format in the request body.
6. Executed the REST API request using the Send button.
7. Checked the API response to verify successful execution.
8. Navigated to the Incident table in ServiceNow.
9. Verified that the newly created incident record was available.

## REST API Configuration

| Configuration | Details |
|---|---|
| Tool | REST API Explorer |
| API Type | Table API |
| HTTP Method | POST |
| Target Table | incident |
| Request Format | JSON |
| Operation | Create Incident |

## Sample JSON Request Body

```json
{
  "short_description": "Laptop is not working",
  "description": "User reported a laptop issue. Requires technical support.",
  "urgency": "2",
  "impact": "2"
}
```

## Key Learning

- Learned how to use ServiceNow REST API Explorer.
- Understood how to create records using the Table API.
- Practiced using the HTTP POST method.
- Learned how to prepare JSON request data.
- Understood how REST API interacts with the Incident table.
- Verified newly created incident records in ServiceNow.

## Result

Successfully practiced creating an incident record in ServiceNow using REST API Explorer and the Table API POST method.
