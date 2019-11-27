### Description

Returns a list with health professionals. The query supports Paging and Sorting. Only Admin user can list information from all health professionals.

### Parameters

```
page: integer The page number.
limit: integer The number of items to return.
sort: array[string] Contains the names of the attributes, separated by commas, that will be used to sort the result of the query. For ascending sort, use the '+' character before the attribute name. For descending sort, use the '-' character before the attribute name. By default, the order is ascending, so the '+' symbol is optional, just enter the attribute.
```

### URL

> GET https://localhost:3001/v1/healthprofessionals

### Curl example

> curl -X GET "https://localhost:3001/v1/healthprofessionals?page=1&limit=20" -H "accept: application/json" -H "Authorization: Bearer YOUR_ACCESS_TOKEN"

### Response body

- `200` Successful requisition.
    ```json
    [
      {
        "id": "5db06595e59316737e2878a2",
        "username": "healthprofessional02",
        "institution_id": "5db05279fcfefe5c3de20497",
        "children_groups": [
          {
            "id": "5db065a5e59316737e2878a3",
            "name": "Group One",
            "children": [
              {
                "id": "5db05289fcfefe5c3de20498",
                "username": "BR0001",
                "institution_id": "5db05279fcfefe5c3de20497",
                "gender": "male",
                "age": 11
              }
            ],
            "school_class": "4th Grade"
          }
        ]
      }
    ]
    ```

- `401` [Authentication Error](https://github.com/ocariot/account/wiki/Authentication-error)

- `403` [Permission Error](https://github.com/ocariot/account/wiki/Permission-Error)

- `429` [Too Many Requests Error](https://github.com/ocariot/account/wiki/Too-Many-Requests-Error)
    
- `500` [Internal Server Error](https://github.com/ocariot/account/wiki/Internal-Server-Error)
