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
| **context** | Besides the data of the sensor itself, the Object contains data of the actual current data of each node and sensor of the sensor's network. So, you can refer not only to the sensor itself but to parameters of other sensors and nodes of the same network at the time (timestamp) when the sensor reported its data (payload) |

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
