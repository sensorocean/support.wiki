Sensors send MQTT messages to the MQTT gateway of the platform. The Controller gets the data and transforms it into a JSON object (Object) of the following format:

### Sensor key/value pairs
- **sensorid**: the sensor's ID
- **sensorname**: the sensor's Name
- **sensortype**: the sensor's type, one of the [MySensors S_* Types](https://www.mysensors.org/download/serial_api_20#presentation)
- **timestamp**: a UNIX timestamp in milliseconds when the data from the sensor was generated
- **payload**: a value of the data from the sensor
- **type**: a type of the payload from the sensor (a type of variable), one of the [MySensors V_* Types](https://www.mysensors.org/download/serial_api_20#set,-req)

### The Sensor's node (Node) key/value pairs
- **nodeid**: the ID of the Node
- **nodename**: the Name of the Node
- **nodebatterylevel**: the level of the battery of the Node, if available

### The Sensor's network (Network) key/value pairs
- **gatewayid**: a gateway's ID of Network
- **latitude**: latitude of the current position of the Network
- **longitude**: longitude of the current position of the Network
- **positiontime**: a UNIX timestamp in milliseconds when the current position of Network was set

### Context of the Sensor key/value pairs

Besides the data of the Sensor itself, the Object contains key/value pairs of the actual current data of each node and sensor of the Network.
So, you can refer not only to the Sensor itself but to parameters
of other sensors and nodes of the same network at the time (timestamp) when the Sensor reported its data (payload):

- **context.nodes**: an array of the nodes of the Network. Each element of the array contains the following key/value pairs:
  - **id**: the node's ID
  - **name**: the node's name
  - **battery_level**: the level of the battery of the node, if available
  - **sensors**: an array of the sensors of the node. Each element of the array contains the following key/value pairs:
    - **id**: the sensor's ID
    - **name**: the sensor's name
    - **value**: the sensor's value
    - **timestamp**: a UNIX timestamp in milliseconds when the sensor's value was set
    - **type**: the sensor's type, one of the [MySensors S_* Types](https://www.mysensors.org/download/serial_api_20#presentation)
    - **uploaded**: a UNIX timestamp in milliseconds when the sensor's value was uploaded to the server
    - **history**: an array of the last five sensor's values in backward order
    (i.e. indexes from 0 to 4, where 0 means the latest). Each element of the array contains the following key/value pairs:
      - **value**: the sensor's value
      - **timestamp**: a UNIX timestamp in milliseconds when the sensor's value was set

Please, note that if your network contains too many elements, the Context of the Object could be
absent. This is done to support the performance of the system.
