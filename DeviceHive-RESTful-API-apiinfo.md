# ApiInfo

Represents meta-information about the current API.

## Methods

| Method                                                    | Authorization | Uri                      | Description                                               |
| :-------------------------------------------------------- | :------------ | :----------------------- | :-------------------------------------------------------- |
| [get](DeviceHive-RESTful-API-apiinfo-d-get)               | None          | GET /info                | Gets meta-information of the current API.                 |
| [getCluster](DeviceHive-RESTful-API-apiinfo-d-getcluster) | None          | GET /info/config/cluster | Returns information about cluster (Kafka, Zookeeper etc.) |

## Resource Representation

```text
{
    "apiVersion": {string},
    "serverTimestamp": {datetime},
    "webSocketServerUrl": {string}
}
```

| Property Name      | Type     | Description               |
| :----------------- | :------- | :------------------------ |
| apiVersion         | string   | API version               |
| serverTimestamp    | datetime | Current server timestamp. |
| webSocketServerUrl | string   | WebSocket server URL.     |
