Sensors send MQTT messages to the MQTT gateway of the platform. The Controller gets the data and transforms it into a JSON object (**Object**) of the following key/value pairs:

| Key | Description |
| --- | ----------- |
| **sensorid** | The sensor's ID |
| **sensorname** | The sensor's name |
| **sensortype** | The sensor's type, one of the [MySensors S_* Types](https://www.mysensors.org/download/serial_api_20#presentation) |
| **timestamp** | UNIX timestamp in milliseconds when the data from the sensor was generated |
| **payload** | Value of the data from the sensor |
| **type** | Type of the payload from the sensor (a type of variable), one of the [MySensors V_* Types](https://www.mysensors.org/download/serial_api_20#set,-req) |
| **nodeid** | The ID of the sensor's node |
| **nodename** | The name of the sensor's node |
| **nodebatterylevel** | The level of the battery of the sensor's node, if available |
| **gatewayid** | Gateway's ID of the sensor's network |
| **latitude** | Latitude of the current position of the sensor's network |
| **longitude** | Longitude of the current position of the sensor's network |
| **positiontime** | UNIX timestamp in milliseconds when the current position of sensor's network was set |
| [**context**](https://github.com/sensorocean/support/wiki/Workflow:-Format-of-sensor's-data#context-of-the-sensor) | Besides the data of the sensor itself, the Object contains a) information of the current state of all nodes and sensors in the same network at the time when the sensor reported its data, and b) the results of the workflow methods and scripts. |

> Please, note that if your network contains too many elements, the **context** of the Object could be
> absent. This is done to support the performance of the system.

### Context of the sensor

The **context** key of the Object contains an array of the nodes of the sensor's network. Each element of the **context.nodes** array contains the following key/value pairs:
- **id**: the node's ID
- **name**: the node's name
- **battery_level**: the level of the battery of the node, if available
- **sensors**: an array of the sensors of the node. Each element of the array contains the following key/value pairs:
  - **id**: the sensor's ID
  - **name**: the sensor's name
  - **value**: the sensor's value
  - **timestamp**: UNIX timestamp in milliseconds when the sensor's value was set
  - **type**: the sensor's type, one of the [MySensors S_* Types](https://www.mysensors.org/download/serial_api_20#presentation)
  - **uploaded**: UNIX timestamp in milliseconds when the sensor's value was uploaded to the server
  - **history**: an array of the last five sensor's values in backward order (i.e. indexes from 0 to 4, where 0 means the latest). Each element of the array contains the following key/value pairs:
    - **value**: the sensor's value
    - **timestamp**: UNIX timestamp in milliseconds when the sensor's value was set 

In addition to the **nodes** array, the **context** key contains key/value pairs of the results of the workflow methods and scripts, so you can use them at each next workflow step.

### JSON Object Example

```
{
  "sensorid": 1,
  "sensorname": "Soil Moisture 01 (%)",
  "sensortype": 35,
  "payload": 62.0,
  "timestamp": 1588778641852,
  "type": 37,
  "nodeid": 1,
  "nodename": "Soil Moisture Node",
  "nodebatterylevel": "89.0",
  "gatewayid": "5ca462ab-f41h-4ab9-9b65-7120bc412f45",
  "latitude": 46.80362869977369,
  "longitude": 7.150007486343385,
  "positiontime": 1588778641852,
  "context": {
    "nodes": [
      {
        "id": 0,
        "name": "Gateway Node",
        "battery_level": "",
        "sensors": []
      },
      {
        "id": 1,
        "name": "Soil Moisture Node",
        "battery_level": "89.0",
        "sensors": [
          {
            "id": 1,
            "name": "Soil Moisture 01 (%)",
            "timestamp": 1588778641852,
            "type": 35,
            "uploaded": 1588778648852,
            "value": 62.0,
            "history": [
              { "timestamp": 1588778641852, "value": 62.0 },
              { "timestamp": 1588775041852, "value": 63.2 },
              { "timestamp": 1588771441852, "value": 64.0 },
              { "timestamp": 1588767841852, "value": 65.5 },
              { "timestamp": 1588764241852, "value": 67.0 }
            ]
          }
        ]
      },
      {
        "id": 2,
        "name": "Temp and Hum Node",
        "battery_level": "",
        "sensors": [
          {
            "id": 0,
            "name": "Temperature C",
            "timestamp": 1588778633072,
            "type": 6,
            "uploaded": 1588778633078,
            "value": 24,
            "history": [
              { "timestamp": 1588778612885, "value": 24 },
              { "timestamp": 1588778594029, "value": 23 },
              { "timestamp": 1588778572563, "value": 23 },
              { "timestamp": 1588778552454, "value": 23 },
              { "timestamp": 1588778532282, "value": 22 }
            ]
          },
          {
            "id": 1,
            "name": "Humidity %",
            "timestamp": 1588778633233,
            "type": 7,
            "uploaded": 1588778633078,
            "value": 45.0,
            "history": [
              { "timestamp": 1588778613040, "value": 45.0 },
              { "timestamp": 1588778594150, "value": 45.0 },
              { "timestamp": 1588778572700, "value": 44.0 },
              { "timestamp": 1588778552613, "value": 44.0 },
              { "timestamp": 1588778532427, "value": 44.0 }
            ]
          }
        ]
      }
    ]
  }
}
```