# Device

Represents a device, a unit that runs microcode and communicates to this API.

## Methods

| Method                                               | Authorization                          | Uri                 | Description                                                                                       |
| :--------------------------------------------------- | :------------------------------------- | :------------------ | :------------------------------------------------------------------------------------------------ |
| [list](DeviceHive-RESTful-API-device-d-list)         | Access JSON Web Token (GetDevice)      | GET /device         | Gets list of devices.                                                                             |
| [count](DeviceHive-RESTful-API-device-d-count)       | Access JSON Web Token (GetDevice)      | GET /device/count   | Gets count of devices.                                                                            |
| [get](DeviceHive-RESTful-API-device-d-get-2)         | Access JSON Web Token (GetDevice)      | GET /device/{id}    | Gets information about device.                                                                    |
| [register](DeviceHive-RESTful-API-device-d-register) | Access JSON Web Token (RegisterDevice) | PUT /device/{id}    | Registers or updates a device. For initial device registration, only 'name' property is required. |
| [delete](DeviceHive-RESTful-API-device-d-delete-1)   | Access JSON Web Token (RegisterDevice) | DELETE /device/{id} | Deletes an existing device.                                                                       |

## Resource Representation

```text
{
    "id": {string},
    "name": {string},
    "data": {object},
    "networkId": {integer},
    "deviceTypeId": {integer},
    "isBlocked": {boolean}
}
```

| Property Name | Type    | Description                                             |
| :------------ | :------ | :------------------------------------------------------ |
| id            | string  | Device unique identifier.                               |
| name          | string  | Device display name.                                    |
| data          | object  | Device data, a JSON object with an arbitrary structure. |
| networkId     | integer | Associated network id.                                  |
| deviceTypeId  | integer | Associated device type id.                              |
| isBlocked     | boolean | Indicates whether device is blocked.                    |
