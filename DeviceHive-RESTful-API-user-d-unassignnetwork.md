# unassignNetwork
Removes association between network and user.

## Request

**HTTP Request**

DELETE /user/{id}/network/{networkId}  
**Parameters**

| Parameter Name | Required | Type    | Description        |
| :------------- | :------- | :------ | :----------------- |
| id             | Yes      | integer | User identifier    |
| networkId      | Yes      | integer | Network identifier |

**Authorization**

Access JSON Web Token (ManageUser)

**Request Body**

Do not supply a request body with this method.

## Response

If successful, this method returns an empty response body.

