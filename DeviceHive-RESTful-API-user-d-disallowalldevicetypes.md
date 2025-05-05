# disallowAllDeviceTypes
Allows all device types for user.

## Request

**HTTP Request**

```text
DELETE /user/{id}/devicetype/all
```

**Parameters**

| Parameter Name | Required | Type    | Description      |
| :------------- | :------- | :------ | :--------------- |
| id             | Yes      | integer | User identifier. |

**Authorization**

Access JSON Web Token (ManageUser)

**Request Body**

In the request body, supply the empty object.

## Response

If successful, this method returns an empty response body.

