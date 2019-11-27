### Description

Returns a list with families. The query supports Paging and Sorting. Only Admin users can list information of all families.

### Parameters

```
page: integer The page number.

limit: integer The number of items to return.

sort: array[string] Contains the names of the attributes, separated by commas, that will be used to sort the result of the query. For ascending sort, use the '+' character before the attribute name. For descending sort, use the '-' character before the attribute name. By default, the order is ascending, so the '+' symbol is optional, just enter the attribute.
```

### URL

> GET https://localhost:3001/v1/families

### Curl example

> curl -X GET "https://localhost:3001/v1/families?page=1&limit=20" -H "accept: application/json" -H "Authorization: Bearer YOUR_ACCESS_TOKEN"

### Response body

- `200` Successful requisition.
    ```json
    [
        {
            "id": "5a62be07de34500146d9c544",
            "username": "family01",
            "children": [
              {
                "id": "5a62be07de34500146d9c544",
                "username": "BR9999",
                "gender": "male",
                "age": 11,
                "institution_id": "5a62be07de34500146d9c624"
              }
            ],
            "institution_id": "5a62be07de34500146d9c624"
        }
    ]
    ```

- `401` [Authentication Error](https://github.com/ocariot/account/wiki/Authentication-error)

- `403` [Permission Error](https://github.com/ocariot/account/wiki/Permission-Error)

- `429` [Too Many Requests Error](https://github.com/ocariot/account/wiki/Too-Many-Requests-Error)
    
- `500` [Internal Server Error](https://github.com/ocariot/account/wiki/Internal-Server-Error) 
