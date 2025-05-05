# network/insert
Inserts new network.

## Request Message

**Authorization**

Access JSON Web Token (ManageNetwork)

**Message Representation**

```text
{
    "action": {string},
    "requestId": {object},
    "network": {
        "name": {string},
        "description": {string}
    }
}
```

**Message Parameters**

|                     |     |        |                                                                         |
| :------------------ | :-- | :----- | :---------------------------------------------------------------------- |
| action              | Yes | string | Action name: network/insert                                             |
| requestId           | No  | object | Request unique identifier, will be passed back in the response message. |
| network             | Yes | object | [Network](doc:network) resource to insert.                              |
| network.name        | No  | string | Network display name.                                                   |
| network.description | No  | string | Network short description.                                              |

## Server Message

**Message Representation**

```text
{
    "action": {string},
    "status": {string},
    "requestId": {object},
    "network": {
        "id": {int}
    }
}
```

**Message Parameters**

| Property Name | Type   | Description                                                    |
| :------------ | :----- | :------------------------------------------------------------- |
| action        | string | Action name: network/insert                                    |
| status        | string | Operation execution status (success or error).                 |
| requestId     | object | Request unique identifier as specified in the request message. |
| network.id    | int    | Created network ID.                                            |

