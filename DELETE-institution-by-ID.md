### Description

Deletes an institution by its ID. Only Admin user can do this.

### Parameters

```
institution_id: string (A 24-byte hex ID)
```

### URL

> DELETE https://localhost:3001/v1/institutions/{institution_id}

### Curl example

> curl -X DELETE "https://localhost:3001/v1/institutions/5a62be07de34500146d9c544" -H "accept: */*" -H "Authorization: Bearer YOUR_ACCESS_TOKEN"

### Response body

- `204` Operation performed successfully. There is no data to be returned.
    
- `400` Validation errors
    - [Invalid institution_id](https://github.com/ocariot/account/wiki/Validation-errors#invalid-id)

    - Institution is associated with one or more registered users in the platform.
        ```json
        {
          "code": 400,
          "message": "The institution is associated with one or more users."
        }
        ```

- `401` [Authentication Error](https://github.com/ocariot/account/wiki/Authentication-error)

- `403` [Permission Error](https://github.com/ocariot/account/wiki/Permission-Error)

- `429` [Too Many Requests Error](https://github.com/ocariot/account/wiki/Too-Many-Requests-Error)
    
- `500` [Internal Server Error](https://github.com/ocariot/account/wiki/Internal-Server-Error)   
