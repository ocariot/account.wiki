### Description

Returns a unique child by id. Admin, Educator, and Health Professional users can list any child's information. Child user can list only their own information, and Family user can only list information of their own children (the last two rules are guaranteed by the API gateway).

### Parameters

```
child_id: string (A 24-byte hex ID)
```

### URL

> GET https://localhost:3001/v1/children/{child_id}

### Curl example

> curl -X GET "https://localhost:3001/v1/children/5a62be07de34500146d9c544" -H "accept: application/json" -H "Authorization: Bearer YOUR_ACCESS_TOKEN"

### Response body

- `200` Successful requisition.
    ```json
    {
      "id": "5db1cf6c099ed31587a74cf4",
      "username": "BR99999",
      "institution_id": "5a62be07de34500146d9c624",
      "gender": "male",
      "age": 11
    }
    ```
    
- `400` Validation errors
    - [Invalid child_id](https://github.com/ocariot/account/wiki/Validation-errors#invalid-id)

- `401` [Authentication Error](https://github.com/ocariot/account/wiki/Authentication-error)

- `403` [Permission Error](https://github.com/ocariot/account/wiki/Permission-Error)

- `404` [Not Found Error](https://github.com/ocariot/account/wiki/Not-Found-Error)

- `429` [Too Many Requests Error](https://github.com/ocariot/account/wiki/Too-Many-Requests-Error)
    
- `500` [Internal Server Error](https://github.com/ocariot/account/wiki/Internal-Server-Error) 
