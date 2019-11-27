### Description

Returns a unique application by id. Admin user can list information of any Application. Applications users can list only their own information (guaranteed by API Gateway).

### Parameters

```
application_id: string (A 24-byte hex ID)
```

### URL

> GET https://localhost:3001/v1/applications/{application_id}

### Curl example

> curl -X GET "https://localhost:3001/v1/applications/5a62be07de34500146d9c544" -H "accept: application/json" -H "Authorization: Bearer YOUR_ACCESS_TOKEN"

### Response body

- `200` Successful requisition.
    ```json
    {
      "id": "5db32930bec1431c51ae15fb",
      "username": "APPBR01",
      "institution_id": "5a62be07de34500146d9c624",
      "application_name": "Raspberry Pi 3 Model B+"
    }
    ```
    
- `400` Validation errors
    - [Invalid application_id](https://github.com/ocariot/account/wiki/Validation-errors#invalid-id)

- `401` [Authentication Error](https://github.com/ocariot/account/wiki/Authentication-error)

- `403` [Permission Error](https://github.com/ocariot/account/wiki/Permission-Error)

- `404` [Not Found Error](https://github.com/ocariot/account/wiki/Not-Found-Error)

- `429` [Too Many Requests Error](https://github.com/ocariot/account/wiki/Too-Many-Requests-Error)
    
- `500` [Internal Server Error](https://github.com/ocariot/account/wiki/Internal-Server-Error) 
