### Description

Register a new children group, and associated it with a Health Professional. Only Health Professional user can create groups of children and for himself (guaranteed by the API Gateway).

### Parameters

```
healthprofessional_id: string (A 24-byte hex ID)
```

### URL

> POST https://localhost:3001/v1/healthprofessionals/{healthprofessional_id}/children/groups

### Request body
```json
{
  "name": "Group One",
  "children": [
    "5db1f8f0bbaa611e0b1d5e52", "5db1da62bbaa611e0b1d5e50"
  ],
  "school_class": "4th Grade"
}
```

### Curl example

> curl -X POST "https://localhost:3001/v1/healthprofessionals/5a62be07de34500146d9c544/children/groups" -H "accept: application/json" -H "Authorization: Bearer YOUR_ACCESS_TOKEN" -H "Content-Type: application/json" -d "{\"name\":\"Group One\",\"children\":[\"5db1f8f0bbaa611e0b1d5e52\",\"5db1da62bbaa611e0b1d5e50\"],\"school_class\":\"4th Grade\"}"

### Response body

- `201` Children group saved sucessfully and associated with health professional.
    ```json
    {
      "id": "5db31277bec1431c51ae15fa",
      "name": "Group One",
      "children": [
        {
          "id": "5db1f8f0bbaa611e0b1d5e52",
          "username": "BR0001",
          "institution_id": "5db05279fcfefe5c3de20497",
          "gender": "male",
          "age": 12
        },
        {
          "id": "5db1da62bbaa611e0b1d5e50",
          "username": "BR0002",
          "institution_id": "5db05279fcfefe5c3de20497",
          "gender": "male",
          "age": 11
        }
      ],
      "school_class": "4th Grade"
    }
    ```

- `400` Validation errors
    - [Invalid JSON format](https://github.com/ocariot/account/wiki/Validation-errors#invalid-json-format)

    - [Invalid health professional id](https://github.com/ocariot/account/wiki/Validation-errors#invalid-id)

    - [Invalid value of children](https://github.com/ocariot/account/wiki/Validation-errors#invalid-children-attribute-type)

    - [Some ids of children set to null or undefined](https://github.com/ocariot/account/wiki/Validation-errors#invalid-children-items)

    - [Unregistered children](https://github.com/ocariot/account/wiki/Validation-errors#unregistered-children)
        - Example
            ```json
            {
              "code": 400,
              "message": "It is necessary for children to be registered before proceeding.",
              "description": "The following IDs were verified without registration: 5db05279fcfefe5c3de20497, 5a62be07de34500146d9c544"
            }
            ```
            
    - [When there is at least one empty id in the children attribute](https://github.com/ocariot/account/wiki/Validation-errors#empty-ids-in-children-attribute)
            
    - [When there is at least one invalid id in the children attribute](https://github.com/ocariot/account/wiki/Validation-errors#ids-with-invalid-format-in-children)
        - Example
            ```json
            {
              "code": 400,
              "message": "One or more request fields are invalid...",
              "description": "The following IDs from children attribute are not in valid format: 5a62be07de34500146d9c5434, 5db05279fcfefe5c3de204971"
            }
            ```
        
    - [Missing fields](https://github.com/ocariot/account/wiki/Validation-errors#missing-fields)
        - Example
        ```json
        {
          "code": 400,
          "message": "Required fields were not provided...",
          "description": "name, Collection with children IDs are required!"
        }
        ```
        
    - [Empty string](https://github.com/ocariot/account/wiki/Validation-errors#empty-string)
        - Example
        ```json
        {
          "code": 400,
          "message": "One or more request fields are invalid...",
          "description": "name must have at least one character!"
        }
        ```
        
    - [Invalid string](https://github.com/ocariot/account/wiki/Validation-errors#invalid-string)
        - Example
        ```json
        {
          "code": 400,
          "message": "One or more request fields are invalid...",
          "description": "name must be a string!"
        }
        ```

- `401` [Authentication Error](https://github.com/ocariot/account/wiki/Authentication-error)

- `403` [Permission Error](https://github.com/ocariot/account/wiki/Permission-Error)

- `404` [Not Found Error](https://github.com/ocariot/account/wiki/Not-Found-Error)

- `409` [Conflict Error](https://github.com/ocariot/account/wiki/Conflict-Error)

- `429` [Too Many Requests Error](https://github.com/ocariot/account/wiki/Too-Many-Requests-Error)
    
- `500` [Internal Server Error](https://github.com/ocariot/account/wiki/Internal-Server-Error)
