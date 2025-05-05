# delete
Deletes an existing user.

## Request

**HTTP Request**

```text
DELETE /user/{id}
```

**Parameters**

Parameter Name	Required	Type	Description  
id	Yes	integer	User identifier.  
**Authorization**

Access JSON Web Token (ManageUser)

**Request Body**

Do not supply a request body with this method.

## Response

If successful, this method returns an empty response body.

