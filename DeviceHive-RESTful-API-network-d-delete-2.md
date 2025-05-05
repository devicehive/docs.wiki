# delete
Deletes an existing device network.

## Request

**HTTP Request**

```text
DELETE /network/{id}
```

**Parameters**

| Parameter Name | Required | Type    | Description        |
| :------------- | :------- | :------ | :----------------- |
| id             | Yes      | integer | Network identifier |

**Authorization**

Access JSON Web Token (ManageNetwork)

**Request Body**

Do not supply a request body with this method.

## Response

If successful, this method returns an empty response body.

