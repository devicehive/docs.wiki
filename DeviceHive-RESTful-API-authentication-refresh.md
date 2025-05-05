# refresh
Creates new access token for the given refresh token. This endpoint refreshes as User Jwt Token and also Plugin Jwt Token.

## Request

**HTTP Request**

```text
POST /token/refresh
```

**Authorization**

None

**Request Body**

In the request body, supply a refresh JSON Web Token.

| Property Name | Required | Type   | Description     |
| :------------ | :------- | :----- | :-------------- |
| refreshToken  | Yes      | string | JSON Web Token. |

