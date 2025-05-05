# delete
Deletes an existing device type.

## Request

**HTTP Request**

```text
DELETE /devicetype/{id}
```

**Parameters**

| Parameter Name | Required | Type    | Description             |
| :------------- | :------- | :------ | :---------------------- |
| id             | Yes      | integer | Device type identifier. |

**Authorization**

Access JSON Web Token (ManageDeviceType)

**Request Body**

Do not supply a request body with this method.

## Response

If successful, this method returns an empty response body.

