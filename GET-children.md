### Description

Returns a list with children. The query supports Paging and Sorting. Admin, Educator, and Health Professional users can list information from all Child user.

### Parameters

```
page: integer The page number.

limit: integer The number of items to return.

sort: array[string] Contains the names of the attributes, separated by commas, that will be used to sort the result of the query. For ascending sort, use the '+' character before the attribute name. For descending sort, use the '-' character before the attribute name. By default, the order is ascending, so the '+' symbol is optional, just enter the attribute.
```

### URL

> GET https://localhost:3001/v1/children

### Curl example

> curl -X GET "https://localhost:3001/v1/children?page=1&limit=20" -H "accept: application/json" -H "Authorization: Bearer YOUR_ACCESS_TOKEN"

### Response body

- `200` Successful requisition.
    ```json
    [
        {
          "id": "5db1cf6c099ed31587a74cf4",
          "username": "BR99999",
          "institution_id": "5a62be07de34500146d9c624",
          "gender": "male",
          "age": 11
        }
    ]
    ```

- `401` [Authentication Error](https://github.com/ocariot/account/wiki/Authentication-error)

- `403` [Permission Error](https://github.com/ocariot/account/wiki/Permission-Error)

- `429` [Too Many Requests Error](https://github.com/ocariot/account/wiki/Too-Many-Requests-Error)
    
- `500` [Internal Server Error](https://github.com/ocariot/account/wiki/Internal-Server-Error) 
