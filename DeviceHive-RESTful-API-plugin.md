# Plugin

Represents a plugin to this API.

## Methods

| Method                                                 | Authorization                             | Uri                   | Description       |
| :----------------------------------------------------- | :---------------------------------------- | :-------------------- | :---------------- |
| [register](DeviceHive-RESTful-API-plugin-d-register-1) | Access JSON User Web Token (ManagePlugin) | POST /plugin/register | Registers plugin. |

## Resource Representation

```text
{
  "name": {string},
  "description": {string},
  "parameters": {object}
}
```

| Property Name | Type   | Description                 |
| :------------ | :----- | :-------------------------- |
| name          | string | Plugin name                 |
| description   | string | Plugin description          |
| parameters    | object | Json object with parameters |
