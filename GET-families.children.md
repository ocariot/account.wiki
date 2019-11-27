### Description

Returns a list with children associated with a family. The query supports Paging and Sorting. Admin user can list information of any Child user. Family user can list only their own children (guaranteed by API Gateway).

### Parameters

```
family_id: string (A 24-byte hex ID)

page: integer The page number.

limit: integer The number of items to return.

sort: array[string] Contains the names of the attributes, separated by commas, that will be used to sort the result of the query. For ascending sort, use the '+' character before the attribute name. For descending sort, use the '-' character before the attribute name. By default, the order is ascending, so the '+' symbol is optional, just enter the attribute.
```

### URL

> GET https://localhost:3001/v1/families/{family_id}/children

### Curl example

> curl -X GET "https://localhost:3001/v1/families/5a62be07de34500146d9c544/children?page=1&limit=20" -H "accept: application/json" -H "Authorization: Bearer YOUR_ACCESS_TOKEN"

### Response body

- `200` Successful requisition.
    ```json
    [
      {
        "id": "5db1cf65099ed31587a74cf3",
        "username": "BR0001",
        "institution_id": "5db05279fcfefe5c3de20497",
        "gender": "male",
        "age": 11
      },
      {
        "id": "5db1da62bbaa611e0b1d5e50",
        "username": "BR0002",
        "institution_id": "5db05279fcfefe5c3de20497",
        "gender": "male",
        "age": 11
      }
    ]
    ```

- `400` Validation errors
    - [Invalid family id](https://github.com/ocariot/account/wiki/Validation-errors#invalid-id)

- `401` [Authentication Error](https://github.com/ocariot/account/wiki/Authentication-error)

- `403` [Permission Error](https://github.com/ocariot/account/wiki/Permission-Error)

- `404` [Not Found Error](https://github.com/ocariot/account/wiki/Not-Found-Error)

- `429` [Too Many Requests Error](https://github.com/ocariot/account/wiki/Too-Many-Requests-Error)
    
- `500` [Internal Server Error](https://github.com/ocariot/account/wiki/Internal-Server-Error) 
