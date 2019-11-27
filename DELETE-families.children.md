### Description

Disassociate a child from a family by id. Only Admin user can do this.

#### Parameters

```
family_id: string (A 24-byte hex ID)
child_id: string (A 24-byte hex ID)
```

### URL

> DELETE https://localhost:3001/v1/families/{family_id}/children/{child_id}

### Curl example

> curl -X DELETE "https://localhost:3001/v1/families/5db202c1bbaa611e0b1d5e53/children/5db1f8f0bbaa611e0b1d5e52" -H "accept: */*" -H "Authorization: Bearer YOUR_ACCESS_TOKEN"

#### Response body

- `204` Operation performed successfully. There is no data to be returned.
    
- `400` Validation errors
    - [Invalid family_id](https://github.com/ocariot/account/wiki/Validation-errors#invalid-id)
    - [Invalid child_id](https://github.com/ocariot/account/wiki/Validation-errors#invalid-id)

- `401` [Authentication Error](https://github.com/ocariot/account/wiki/Authentication-error)

- `403` [Permission Error](https://github.com/ocariot/account/wiki/Permission-Error)

- `404` [Not Found Error](https://github.com/ocariot/account/wiki/Not-Found-Error)

- `429` [Too Many Requests Error](https://github.com/ocariot/account/wiki/Too-Many-Requests-Error)
    
- `500` [Internal Server Error](https://github.com/ocariot/account/wiki/Internal-Server-Error) 
