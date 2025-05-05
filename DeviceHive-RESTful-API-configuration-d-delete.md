# delete
Deletes a property.

## Request

**HTTP Request**

```text
DELETE /configuration/{name}
```

**Parameters**

| Parameter Name | Required | Type   | Description                   |
| :------------- | :------- | :----- | :---------------------------- |
| name           | Yes      | string | Configuration parameter name. |

**Authorization**

JSON Web Token (ManageConfiguration)

**Request Body**

Do not supply a request body with this method.

## Response

If successful, this method returns an empty response body.

