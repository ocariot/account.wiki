### Description

Returns list with all groups of children associated with a Health Professional. The query supports Paging and Sorting. Only Health Professional users can list their own groups of children (guaranteed by the API Gateway).

### Parameters

```
healthprofessional_id: string (A 24-byte hex ID)

page: integer The page number.

limit: integer The number of items to return.

sort: array[string] Contains the names of the attributes, separated by commas, that will be used to sort the result of the query. For ascending sort, use the '+' character before the attribute name. For descending sort, use the '-' character before the attribute name. By default, the order is ascending, so the '+' symbol is optional, just enter the attribute.
```

### URL

> GET https://localhost:3001/v1/healthprofessionals/{healthprofessional_id}/children/groups

### Curl example

> curl -X GET "https://localhost:3001/v1/healthprofessionals/5a62be07de34500146d9c544/children/groups?page=1&limit=20" -H "accept: application/json" -H "Authorization: Bearer YOUR_ACCESS_TOKEN"

### Response body

- `200` Successful requisition.
    ```json
    [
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
    ]
    ```

- `400` Validation errors
    - [Invalid health professional id](https://github.com/ocariot/account/wiki/Validation-errors#invalid-id)

- `401` [Authentication Error](https://github.com/ocariot/account/wiki/Authentication-error)

- `403` [Permission Error](https://github.com/ocariot/account/wiki/Permission-Error)

- `404` [Not Found Error](https://github.com/ocariot/account/wiki/Not-Found-Error)

- `429` [Too Many Requests Error](https://github.com/ocariot/account/wiki/Too-Many-Requests-Error)
    
- `500` [Internal Server Error](https://github.com/ocariot/account/wiki/Internal-Server-Error) 
