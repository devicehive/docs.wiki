# network/delete
Deletes an existing network.

## Request Message

**Authorization**

Access JSON Web Token (ManageNetwork)

**Message Representation**

```text
{
    "action": {string},
    "requestId": {object},
    "networkId": {int}
}
```

**Message Parameters**

| Property Name | Required | Type   | Description                                                             |
| :------------ | :------- | :----- | :---------------------------------------------------------------------- |
| action        | Yes      | string | Action name: network/delete                                             |
| requestId     | No       | object | Request unique identifier, will be passed back in the response message. |
| networkId     | Yes      | int    | Network unique identifier.                                              |

## Server Message

**Message Representation**

```text
{
"action": {string},
"status": {string},
"requestId": {object}
}
```

**Message Parameters**

| Property Name | Type   | Description                                                    |
| :------------ | :----- | :------------------------------------------------------------- |
| action        | string | Action name: network/delete                                    |
| status        | string | Operation execution status (success or error).                 |
| requestId     | object | Request unique identifier as specified in the request message. |

