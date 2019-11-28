**Description**

There was an attempt to perform an opertaion on a resource with information already existing on another resource of the same type.

**Pattern error**

```json
{
  "code": 409,
  "message": "{resource name} is already registered..."
}
```

The resource names currently used are:
- Application
- Child
- Children Group
- Educator
- Family
- Health Professional
- Institution